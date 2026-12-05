<!-- Trusted provenance: F-d3ee93316fda; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-d3ee93316fda

## Purpose

F-d3ee93316fda performs an ordered sequence of indirect calls, numerically derived memory accesses, global-state updates, and repeated byte publications. Its visible continuation ends in an unconditional loop, not a normal return.

An application-level purpose is not established. Repeated clearing and publication could suggest initialization or control activity, but that is **inferred intent**, not an acceptance requirement. Labels associated with global storage do not establish reset, exception, or supervisory semantics.

This contract distinguishes:

- **Established static evidence:** accesses, data dependencies, widths, and ordering visible in the supplied representation.
- **Inferred intent:** interpretations not required by the represented behavior.
- **documented_only:** unresolved interfaces, execution semantics, or environmental requirements.

All execution claims are conditional on preceding accesses completing and preceding dependencies returning.

## Interface

### Explicit arguments

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit quantity | No explicit use in the visible body. |
| Second | Opaque 32-bit quantity | No explicit use in the visible body. |
| Third | Address of a 16-bit quantity | Used as a numeric address operand and as a direct halfword destination. |
| Fourth | Opaque 16-bit quantity | Supplies several early halfword stores. |

There is no explicit length, capacity, allocation descriptor, or error-output argument.

The third argument does not establish an array or bounded object. Its numeric address is multiplied by constants to obtain absolute destinations. Supplying a valid two-byte object at the original address is insufficient to establish validity of the other accesses.

The first two arguments are unused in explicit data flow only. Their relevance to an incompletely represented calling convention is **documented_only**.

### Additional incoming state

The body also consumes:

- A control-related incoming quantity used to form the first indirect-call target.
- An incoming word-sized quantity shifted left by four for that call.
- An incoming signed 16-bit quantity supplying early store data.
- Secondary outputs associated with later calls, including address-like quantities not represented as ordinary return values.

These values have no established default. A portable four-argument interface alone does not describe all represented inputs.

### Outputs and completion

No return value, status code, or completed output object is represented. Observable outputs are memory accesses, global updates, and dependency invocations.

If all preceding operations complete, execution reaches indefinite repetition. A fault, external interruption, or nonreturning dependency can prevent that continuation; none is represented as successful completion.

### Preconditions

Every reached call target must be executable under the actual calling convention. Every reached memory access must satisfy the environment’s permission, alignment, width, and address-interpretation requirements.

No visible validation enforces these conditions. Zero, low, overlapping, or arithmetically wrapped addresses are not rejected before use.

## Behavior

### Widths, arithmetic, and layout

Byte, halfword, and word accesses have represented widths of 8, 16, and 32 bits. Some calls produce a represented 64-bit result whose low and high 32-bit portions are separately consumed.

Narrow writes retain the destination-width portion of their data. Explicit unsigned right shifts are zero-filling. Signed left shifts, address multiplication, and signed overflow do not establish portable arithmetic semantics; their exact machine interpretation is **documented_only**. Examples involving wraparound explicitly assume 32-bit modulo arithmetic.

Numeric scaling is not pointer-element advancement. Twice an address means twice its numeric value.

The visible access forms establish individual offsets, not complete structures:

- Byte offsets include 1, 17, and 28.
- Word offsets include 4, 20, and 68.
- One word-oriented group reads a base word and the word at base plus four, and passes base plus twelve to dependencies.

No containing allocation size, field ownership, byte order, or alignment guarantee follows from these forms.

### Entry calls and halfword burst

Four indirect calls precede the first explicit store. The first receives twice the third argument’s numeric address and the hidden word shifted left by four. A later entry call receives the doubled address in both represented argument positions.

Let \(P\) denote the third argument’s numeric address, \(V\) the fourth argument, and \(H\) the incoming signed halfword. These are specification notation, not additional interface fields.

The following eighteen halfword stores occur in order, without an intervening represented call:

| Segment | Ordered stores |
|---|---|
| Initial pair | \(V\) at \(2P\), then the narrowed value of \(H\) shifted left by five at \(P\). |
| First scaled pair | \(V\) at \(128P\), then the same hidden-value-derived halfword at \(64P\). |
| Next three pairs | Each writes \(V\) at \(128P\), then the low sixteen bits of \(P\) shifted left by seven at \(64P\). |
| Final four pairs | Each writes zero at \(128P\), then that same address-derived halfword at \(64P\). |

Repeated stores are distinct events. Aliasing can make different listed destinations overlap.

### First clearing region: three seed observations

After the entry burst, the global address seed is read three times before the first clearing store. In observation order:

1. The first read captures the seed used for the four later alternating destinations.
2. The second read supplies a captured destination equal to thirty-two times that observation.
3. The third read supplies the destination of the first store, scaled by sixty-four.

The six halfword zero stores then target, in order:

| Store | Destination source |
|---|---|
| First | Third seed observation multiplied by 64 |
| Second | Second seed observation multiplied by 32 |
| Third | First seed observation multiplied by \(2^{20}\) |
| Fourth | First seed observation multiplied by \(2^{19}\) |
| Fifth | First seed observation multiplied by \(2^{20}\) |
| Sixth | First seed observation multiplied by \(2^{19}\) |

There is no represented call between these seed reads. That does not establish that separate observations must agree, particularly for externally changing or device-backed storage. Treating all six destinations as derived from one value requires an additional stability assumption.

A separate global clearing slot is then assigned zero. Further assignments of zero to that slot separate later call-driven regions.

### Call-derived halfword updates

Subsequent call groups consume zeros, shifted results, and both halves of paired results. No visible branch interprets a returned quantity as success or failure.

The halfword-update regions use call-derived bases and displacements. Their access patterns include:

- Stores at a base and twice its numeric address.
- A store at the base plus its low twenty-four bits shifted right by fourteen.
- Stores at 256 times a base.
- Stores at that scaled base plus a call-derived displacement.
- Repeated stores to previously used destinations, sometimes replacing earlier data before another call.

The masked offset is between zero and 1023. It does not establish a valid object-relative field.

Several bases are formed by shifting a word left by sixteen. Under 32-bit truncating arithmetic, their low sixteen bits are zero. Narrowing those bases, or narrowing further left shifts of them, therefore produces zero. This does not make every derived halfword zero: one expression extracts bits twenty through twenty-nine, shifts them left by fifteen, and narrows to sixteen bits. Its possible retained values are zero and 32768.

Calls separating access groups remain observable boundaries. They may change memory subsequently read or provide different secondary outputs.

### Explicit zero-address and secondary-output stores

A later region explicitly reduces its address operands to zero and performs twelve halfword stores at numeric address zero. All twelve store zero. There is no null guard.

Later calls supply a primary address-like result and several secondary address-like outputs. The function clears halfwords at those addresses and their numeric doubles, including repeated pairs. Validity, ownership, and allocation extent are not checked.

### Byte routing and word updates

A larger region interleaves dependency calls with unsigned byte reads, byte writes, word reads, and word writes.

A recurring routing operation reads a selector byte and writes to its widened numeric value plus seventeen. Such destinations range from 17 through 272. The selector byte is an address selector, not an established full-width pointer field.

Other accesses read words at derived bases plus four, publish their low byte or a shifted portion, and write words at scaled addresses plus twenty. Some paired byte stores write offset seventeen before offset one.

Selector reads repeated after calls are fresh observations. A later clear need not target the destination of an earlier publication. No transaction, rollback, or restoration protocol is established.

### Secondary global state: distinct captures

The secondary global state slot has a specific sequence of writes and reads:

- Its first represented assignment evaluates to zero.
- Much later, a read is captured before intervening calls. After those calls, the captured value shifted left by five supplies a word store at a call-derived address scaled by four, plus twenty. This store does not reread the slot.
- A later explicit assignment again writes zero.
- Calls and a word-zero store intervene before a fresh state read is captured.
- That fresh capture supplies later byte data and call arguments, including its low byte, a left shift by two, an unsigned right shift by six, and a byte narrowed from an unsigned right shift by twenty-two.
- A further, separate state read supplies an address scaled by \(2^{25}\). That address is captured before another call sequence and later receives a word store at offset twenty.

The zero assignments do not determine the later read values. The earlier snapshot also does not determine either subsequent read.

### Global selector and fixed-word observations

The global address-like selector is independently read at three significant stages:

1. An earlier observation supplies the destination base for a byte clear at offset seventeen.
2. A later observation supplies the destination base for publishing the low byte of the fresh secondary-state capture.
3. After intervening calls, another observation supplies the base for publishing the state capture shifted right by twenty-two and narrowed to a byte.

The third selector observation is retained across further calls. It then supplies a word-read address equal to sixty-four times that captured selector. The resulting word supplies a word store at four times its own numeric value plus twenty.

After that store, the separate secondary-state read described above supplies the \(2^{25}\)-scaled address. Following calls, the previously read word is stored at that address plus twenty. Neither the selector nor the state slot is implicitly reread for these retained-value uses.

The fixed word at numeric address 68 also has distinct observations:

- After a word read from a call-derived base and a byte store of eight at that base plus seventeen, address 68 is read for a dependency argument.
- Calls intervene. The byte at the same retained base plus seventeen is then assigned five, and address 68 is independently read for another dependency argument.
- Much later, address 68 is read again and stored at eight times a fresh unsigned call result plus twenty.

A subsequent word read is not necessarily another read of fixed address 68. Its address is 68 plus an offset formed by retaining the low thirty bits of that call result and shifting right by twenty. The offset ranges from zero to 1023. Calls intervene before this derived read, whose value supplies another word store.

No equality or stability requirement links these observations.

### Later publication and terminal repetition

A later unsigned call result is shifted right by eighteen and assigned to another global slot. The captured shifted value lies between zero and 16383; shifting that capture right by nineteen yields zero. Later calls need not preserve the global assignment.

Before the terminal loop, the function captures an unsigned selector byte from numeric address one. It writes the low byte of a call-derived word shifted left by two to the selected numeric address plus seventeen. The scaled word is retained both as the initial current call value and as the initial source for the loop’s shifted byte publication.

The loop preserves a cross-iteration dependency:

- Its initial five-call group begins with arguments containing the current scaled word and the **previously captured selector shifted left by eighteen**.
- Only after that group does execution reread the selector byte at address one.
- The newly observed selector determines the byte destination for that iteration and is carried into the next iteration’s initial arguments.
- The selected-byte data is the retained publication source shifted right by twenty-two, narrowed to eight bits.
- Another five-call group follows. Its final result, shifted left by two, becomes the next current call value.
- The retained publication source becomes zero at the end of the first iteration and remains zero thereafter.

Thus the first in-loop publication may be nonzero; subsequent in-loop publications supply zero. Their destinations can still vary. Calls before a selector reread can change the selector storage without retroactively changing the selector already passed in that iteration’s initial arguments.

No exit condition is represented.

## Side effects

Visible side effects include direct memory accesses, global writes, indirect calls, and sustained execution.

No explicit allocation, release, ownership transfer, reference-count update, or close operation is identifiable. This establishes nothing about dependency ownership effects. Passing an address does not prove that a dependency borrows it, preserves it, or releases it.

The third argument’s referenced storage is modified without visible ownership acquisition or restoration. Faults and nonreturning calls can leave partial effects.

No error handler, compensation sequence, synchronization, atomicity guarantee, or reentrancy guarantee is represented. Separate global descriptions do not establish nonoverlapping storage.

## Dependencies

The supplied identity map establishes only F-d3ee93316fda. It supplies no opaque function IDs for the indirect callees.

Their identities and equivalences are therefore **documented_only**; assigning additional function IDs would invent provenance. No represented call is established as recursion into F-d3ee93316fda.

Visible invocations pass between zero and four explicit word-sized arguments. Some expose paired results or secondary outputs. Complete calling conventions, preservation rules, termination behavior, and ownership effects remain unresolved.

Dependencies may modify global slots, selector storage, and other memory later read by this function. No purity or memory-preservation assumption is part of this contract.

## Acceptance examples

These are conditional static criteria, not executed tests.

1. **Entry propagation.** With fourth input 0xABCD, the first halfword store carries 0xABCD to twice the third input’s numeric address—not to its next halfword element.

2. **Independent seed reads.** If the three ordered seed observations are respectively 1, 2, and 3, the six clearing destinations are 192, 64, 1048576, 524288, 1048576, and 524288, assuming those accesses are permitted.

3. **Conditional wraparound.** Under 32-bit modulo arithmetic, a third-input address of 0x02000000 scaled by 128 becomes zero. Widening the address calculation changes that assumed behavior.

4. **State snapshot survives calls.** If the first later state capture is 3 and a dependency subsequently changes the slot to 9, the associated word store still receives 96 under defined, nonoverflowing arithmetic. A later explicit state read can observe 9.

5. **Zero assignment does not pin publication.** If a dependency changes the secondary state to 0x004000AB after its second zero assignment but before the fresh capture, the later publications use low byte 0xAB and shifted byte 1, subject to their separately observed selector destinations.

6. **Third selector capture is retained.** If that selector observation is 2 and dependencies later change the global selector to 7, the subsequent scaled word read still targets numeric address 128.

7. **Fixed-word reads remain independent.** If address 68 contains 10 for the first call, 20 for the second, and 30 for the later store, those consumers receive their respective observations. Caching the first read is not equivalent.

8. **Derived offset is not fixed address 68.** If the later unsigned call result is 0x00300000, its masked-and-shifted offset is 3. The subsequent derived word read targets address 71, subject to environmental alignment requirements.

9. **Unsigned routing.** A selector byte of 255 selects destination 272. Signed-byte interpretation would contradict the represented unsigned read.

10. **Loop selector carry.** If the pre-loop selector is 3, the first initial call receives selector contribution 786432. If that call group changes address one to 9, the subsequent write targets 26, and the next iteration carries selector contribution 2359296.

11. **Loop data transition.** With initial scaled publication source 0x00C00000, the pre-loop byte is zero and the first in-loop byte is 3. Later in-loop bytes are zero; their destinations remain freshly selected.

12. **No normal-return requirement.** If accesses complete and dependencies continue returning, the accepted visible continuation is indefinite repetition, not successful return.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the represented function boundary and explicit interface.
- Hidden incoming-state meanings and secondary-output conventions.
- Indirect dependency identities, complete interfaces, and ownership effects.
- Exact signed arithmetic, overflow, and address-conversion semantics.
- Global storage widths where not independently established, and overlap relationships.
- Endianness, alignment, permissions, and device-access semantics.
- Whether low addresses denote mapped storage, devices, or inaccessible memory.
- Environmental stability between separate reads.
- Application-level meaning of clears and publications.
- Effects of omitted regions and fidelity of the represented infinite loop to actual execution.

Suspicious arithmetic and low-address accesses are not silently repaired into safer or more conventional behavior.

## Evidence

This contract uses only the supplied static representation. The prior draft and reviewer feedback are not independent evidence of execution behavior.

The represented access sequence supports the three seed observations, separate secondary-state captures, three global-selector observations, independent fixed-word reads, and terminal selector carry described above.

Supplied notices report omitted unreachable regions and overlapping global symbols. Those notices limit confidence in recovered boundaries and layouts; they establish no additional executed effects.

No runtime tests, implementation execution, external dependency verification, or independent implementation inspection have been performed. All acceptance examples are conditional obligations, not observed results.
