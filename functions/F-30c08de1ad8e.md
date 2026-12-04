<!-- Trusted provenance: F-30c08de1ad8e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-30c08de1ad8e

## Purpose

F-30c08de1ad8e performs an ordered finite sequence of indirect dependency invocations and memory accesses, followed by an unconditional repeating call-and-write phase. No normal return path is represented.

Application-level purpose is **documented_only**. Repeated clearing, scaled numerical addresses, and selected-bit writes suggest initialization or control activity, but do not establish a device, protocol, or subsystem. Labels attached to global storage do not establish reset or supervisor-service semantics.

This contract distinguishes:

- **Established static evidence:** represented operations, widths, ordering, and data dependencies.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** behavior requiring additional implementation, ABI, memory-layout, or execution evidence.

Requirements are conditional on the supplied representation accurately describing executable behavior and execution reaching the operation concerned.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit uninterpreted value | No explicit use is visible. |
| Second | 32-bit uninterpreted value | No explicit use is visible. |
| Third | Pointer to a signed 16-bit element | Repeatedly converted to a 32-bit numerical address used in scaling, shifts, and stores. |
| Fourth | 16-bit uninterpreted value | Repeated halfword-store payload. |

The third argument is not established to identify an array. Multiplication of its numerical address by 64 or 128 is not ordinary element indexing. No length, capacity, ownership flag, or error-output argument is represented.

Additional entry state supplies:

- A 32-bit quantity shifted left by four for the first invocation.
- A signed 16-bit quantity shifted left by five for early stores.
- A control value contributing to the first indirect-call destination.

Later accesses also depend on secondary call outputs whose register definitions and validity are **documented_only**. Four explicit arguments alone are therefore not established to constitute a sufficient invocation interface.

### Outputs and preconditions

The represented return type carries no value; visible control flow never reaches normal completion. Outputs are memory-access events and dependency interactions, not a final result object or stable memory image.

Progress requires every reached indirect target and memory address to support its represented operation. Alignment requirements, ambient state, and secondary outputs must also be suitable. No visible validation enforces these conditions. Neither a non-null third argument nor valid storage at its original address establishes validity of its scaled addresses.

Null and numerical address zero are not explicitly rejected.

## Behavior

### Widths, layout, and arithmetic

Direct accesses comprise 8-bit bytes, 16-bit halfwords, and 32-bit words. Some results are represented as 64-bit quantities whose low and high 32-bit components are used separately. This does not establish a language-level 64-bit return ABI.

Byte and halfword stores retain the low eight and sixteen bits respectively. Unsigned byte reads produce values from 0 through 255. Right shifts of explicitly unsigned 32-bit values are logical. Selecting a paired result’s high component selects bits 32–63.

Address formulas below describe a 32-bit numerical address domain. Low-32-bit wrapping is a useful conditional interpretation, not an established resolution of every signed-looking shift or multiplication. Signed overflow and negative-left-shift behavior remain **documented_only**.

Endianness, access atomicity, and global-storage overlap are unresolved. Offsets such as 1, 4, 12, 17, and 20 are byte offsets; they do not establish a common object layout.

For readability, global storage is described by its role:

- **Scale-source global:** the explicitly represented 32-bit value sampled before initial global-derived halfword clearing.
- **Clear-control global:** repeatedly assigned zero.
- **Secondary data global:** initially assigned a zero-derived value, later sampled, cleared, and sampled again.
- **Address global:** read as a numerical byte-write destination basis and later retained for address derivation.
- **Result global:** assigned an unsigned shifted call result.

These are documentation descriptions, not assertions of independent, non-overlapping objects.

### Entry calls and argument-derived stores

Four indirect invocations precede the first direct store. The first receives twice the third argument’s numerical address and the ambient 32-bit quantity shifted left by four. The third receives the doubled address in both shown argument positions. The other two show no explicit arguments.

The initial halfword events occur in this order:

1. Write the fourth argument at twice the third argument’s numerical address.
2. Write the narrowed ambient signed quantity shifted left by five at the original address.
3. Write the fourth argument at 128 times the original address, then the same ambient-derived halfword at 64 times that address.
4. Perform three more pairs: fourth argument at the 128-times destination, then the low sixteen bits of the original address shifted left by seven at the 64-times destination.
5. Perform four more pairs: zero at the 128-times destination, then that address-derived halfword at the 64-times destination.

Every repeated store remains a distinct represented event. Aliasing can make order determine later contents; externally observable storage can distinguish equal consecutive writes.

### Initial global sampling and clearing

The scale-source global is sampled **three separate times before the first global-derived clear**:

| Sampling order | Retained purpose |
|---|---|
| First read | Basis for the later 1,048,576-times and 524,288-times destinations. |
| Second read | Basis for the 32-times destination. |
| Third read | Basis for the 64-times destination used by the first clear. |

The subsequent halfword stores are: zero at 64 times the third sample; zero at 32 times the second sample; then two repetitions of zero at 1,048,576 times the first sample followed by zero at 524,288 times that first sample.

There is no intervening dependency call between these reads, but their equivalence is not established for the unknown memory environment. They must not be replaced by one captured read.

The clear-control global is then assigned zero. Subsequent setup interleaves further explicit clears with calls receiving zeros, earlier results, shifted results, and low/high result components. No visible branch interprets a result as success or failure.

### Call-derived halfword activity

Six principal groups construct address-like values from high 32-bit result components shifted left by sixteen. Each group follows dependency interactions; dependencies also occur between some stores within a group.

The represented destination relationships include:

- Twice a constructed address.
- The constructed address itself.
- The address plus its low 24 bits logically shifted right by fourteen.
- 256 times the address.
- That 256-times destination plus a dependency-produced displacement.

The first group writes zero at the doubled and selected-offset destinations, then a narrowed address shifted left by two at the doubled destination, followed by a narrowed address shifted left by eight at the original destination.

The second group writes zero at its doubled destination, the preceding group’s retained halfword at its selected-offset destination, zero again at the doubled destination, and its own narrowed left-by-eight value at the original destination.

The remaining four groups carry a preceding group’s retained halfword into the selected-offset store. Their displaced 256-times stores receive, respectively:

- A narrowed expression selecting bits through a low-30-bit mask, a right shift by twenty, and a left shift by fifteen.
- Zero.
- Zero.
- Zero.

Their undisplaced 256-times stores receive narrowed shifts of their respective constructed addresses: left by eight, ten, eight, and eight.

Under a 32-bit bit-vector interpretation, each constructed address has a zero low halfword. Several narrowed payloads consequently become zero. That does not eliminate their store events or establish valid destinations.

The final group is followed by further halfword writes through a low-24-bit-derived address, repeated writes to the final constructed address and its double, and two pairs of zero writes at destinations scaled by 8,388,608 and 4,194,304 from its upper half. Another explicit clear-control-global assignment follows.

### Zero-derived and secondary-output stores

A later call group uses explicitly zeroed unsigned quantities. Its represented shifts remain zero, and twelve subsequent halfword stores reduce to zero-valued stores at numerical address zero.

These accesses are not optional or redirects to safe storage. Whether address zero is writable, device-mapped, or faulting is **documented_only**.

Following further calls:

- A call-produced pointer receives zero at twice its numerical address and at the pointer address.
- Four secondary-output groups supply further destinations.
- The first three groups each perform two pairs of zero halfword stores, doubled address first and original address second.
- The fourth performs one such pair.

The secondary data global then receives a computation reducing to zero. This assignment does not determine its later read values.

### Selector-driven bytes and word fields

The later finite prefix repeatedly interleaves dependencies with selector-byte reads, byte writes, and word accesses.

A common relationship reads an unsigned selector byte and writes a payload at numerical address **selector plus 17**. Such destinations range from 17 through 272 inclusive. No additional object base is represented.

Selector sources include scaled results, retained values advanced by eight, and earlier selectors scaled by two or four, generally with a one-byte source offset. Some source addresses are revisited after unknown calls; those visits are fresh reads.

Payloads include zero, low bytes of shifted results, low bytes of loaded words, unsigned values shifted right by twenty-two, and low-30-bit-masked values shifted right by twenty. The store narrows these expressions to eight bits. In particular, a ten-bit right-by-twenty-two result can lose its upper two bits.

Word stores commonly target four times a result plus 20 or sixteen times a result plus 20. Larger scales also occur. Word reads at offsets zero and four supply further numerical addresses or payloads. One sequence passes an address twelve bytes beyond a derived word base to a dependency.

Other direct byte relationships include writes at offsets 17 and 1 of retained derived addresses, and a byte write at four times a call result plus 28. One retained location receives 8 at offset 17 and, after calls, 5 at that same offset. Intervening dependencies may observe or modify it.

### Global sampling and retention boundaries

Fresh memory samples and retained snapshots have distinct roles.

**First later secondary-data sample.** After a call-derived word store, the secondary data global is read. That captured value survives the following dependency sequence and is subsequently shifted left by five for a word store at four times a newly returned result plus 20. The payload uses the earlier sample, not a fresh read at store time.

**Early address-global sample.** Earlier in the byte-writing phase, the address global is freshly read and zero is written at its sampled numerical value plus 17. Its captured value also supplies later call arguments and, after intervening calls, the source address for a selector read at twice that captured value plus one. Mutating the global does not itself replace this snapshot.

**Secondary-data clear and next sample.** Much later, the secondary data global is explicitly cleared. Five calls follow, then a zero word store at four times a result plus 20. Only after that store is the secondary data global freshly read. Its value may differ from zero because of calls, aliasing, or the execution environment.

That sample is retained across further calls. Its low byte is written at a destination based on a fresh address-global read; after more calls, its right-by-twenty-two value supplies another byte payload. Those payloads use the retained secondary-data sample.

**Distinct late address-global samples.** The first of those two byte writes reads the address global directly for its destination basis. The second freshly reads it again and captures the result before writing at captured value plus 17. These reads are separated by dependencies and need not agree.

The second address-global snapshot then survives five more calls. A word is read at 64 times that retained snapshot. There is no fresh address-global read for this word-read address.

**Separate later secondary-data sample.** The loaded word is written at four times its own numerical value plus 20. The secondary data global is then freshly read again. This new sample, multiplied by 33,554,432, determines a destination basis retained across another call sequence; the previously loaded word is subsequently stored at that basis plus 20.

These boundaries prohibit both replacing fresh reads with older values and replacing retained snapshots with later global contents.

### Fixed-low-address sampling

The word at numerical address 68 is read as a dependency argument after the byte write of 8 described above. After the intervening calls and the byte write of 5, address 68 is read again for another invocation. The second read is not a reuse of the first sample.

Later, address 68 is freshly read for a word store at eight times a call result plus 20. Following another call sequence, a separate word read occurs at **68 plus a retained low-30-bit-masked result shifted right by twenty**. This address can equal 68, but even then it remains a separate read after unknown calls.

No invariant content is established for these locations.

### Terminal setup and repetition

Near the end of the finite prefix, an unsigned call result shifted right by eighteen is assigned to the result global. Its range is 0–16,383. A subsequent logical right shift of that retained reduced value by nineteen is necessarily zero; this conclusion does not extend to unrelated call outputs.

Further word stores propagate retained values to computed destinations. The terminal selector-source index is set to zero. A selector byte is read at numerical address one, and the low byte of a shifted result is written at selector plus 17.

The unconditional loop then repeats:

- Five indirect invocations.
- A fresh selector-byte read at address one.
- A byte write at the newly read selector plus 17.
- Five more indirect invocations, whose final result contributes the shifted call value used by the next iteration.

The first loop payload is the low byte of the retained terminal value logically shifted right by twenty-two. At iteration end, that retained payload value is explicitly replaced by zero. Subsequent corresponding loop writes therefore carry zero.

The selector source address remains one, but its contents can change. No exit, cancellation check, sleep, or backoff is represented.

## Side effects

Direct effects include global assignments and byte, halfword, and word reads and writes at argument-derived, global-derived, call-derived, and fixed numerical addresses. No caller-supplied extent bounds them.

Distinct formulas may alias; stores may affect later reads; overlapping global storage may invalidate assumptions of independence. Unknown dependencies may modify any relevant memory or global state.

No synchronization, transaction boundary, or explicit rollback path is represented. **Dependency-mediated overwrite or restoration remains unknown**, including restoration before failure or non-local control transfer. The absence of rollback logic does not establish that every earlier written value persists after failure.

No direct allocation or release operation is identifiable. This does not establish that dependencies neither allocate nor release memory. Passing an address does not establish borrowing, retention, ownership transfer, or lifetime extension.

No explicit recoverable error path or status validation is visible. Invalid accesses, invalid indirect transfers, non-returning dependencies, faults, or non-local transfers may stop progress. Their concrete manifestations are **documented_only**. Reaching the terminal loop is not guaranteed.

## Dependencies

Only F-30c08de1ad8e has an established identity in the supplied dependency map.

**F-000000000001** is an opaque documentation handle for unresolved indirect invocation sites, not an established identity or a claim that all sites share one callee.

These sites visibly receive zero to four explicit arguments, including numerical addresses, zeros, retained snapshots, shifted quantities, and paired-result components. They produce represented scalar results, paired components, and secondary outputs.

Target identities, calling conventions, hidden arguments, register preservation, memory effects, ownership behavior, error conventions, and return behavior are **documented_only**. A site showing no explicit arguments is not established to have an argument-free ABI.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Initial independent samples.** If the three scale-source reads yield 1, 2, and 3 in that order, halfword clears target 192, then 64, then 1,048,576 and 524,288 twice. Deriving all six stores from one sample is not equivalent.

2. **Payload narrowing.** With fourth argument 0xABCD, its designated halfword stores carry 0xABCD. An ambient signed-halfword value 0x1234 shifted left by five yields halfword payload 0x4680, conditional on the represented shift behavior.

3. **Retained secondary sample.** If the first later secondary-data sample is 3 and intervening dependencies change the global to 9, the specified left-by-five word payload is 96, not 288.

4. **Read after clear and store.** If the secondary data global is cleared but an intervening dependency changes it to 0x00400000 before its specified post-word-store read, the retained sample is 0x00400000. Its later right-by-twenty-two byte payload is 1.

5. **Fresh address samples.** If the two late address-global reads yield 100 and 200, their byte destinations are 117 and 217. If the global later becomes 300, the subsequent word read still uses 64 times the retained second sample: address 12,800.

6. **Separate destination sample.** If the later fresh secondary-data sample is 2, its retained scaled destination is 67,108,864 plus 20. The earlier secondary-data snapshot does not substitute for this read.

7. **Fixed-word resampling.** If address 68 supplies 7 for the first invocation and is changed to 11 before the second read, the second invocation receives 11.

8. **Selector bounds and changes.** Selectors 0 and 255 target addresses 17 and 272. Terminal selector changes from 2 to 7 change destinations from 19 to 24; caching the selector across iterations is not equivalent.

9. **Terminal payload transition.** A retained value 0x00C00000 produces first-loop payload 3. Subsequent corresponding payloads are zero.

10. **Failure and completion.** Unknown dependencies may restore earlier destinations before failing. No explicit function-level rollback is required by the representation. If every dependency returns and every access succeeds, execution continues in the unconditional loop rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Application purpose and execution environment.
- Accuracy of the represented boundary and signature.
- Ambient-state definitions and secondary-output ABI.
- Indirect-target identities and contracts.
- Exact widths, signedness, and overlap of some global storage.
- Signed arithmetic, overflow, alignment, endianness, and atomicity.
- Memory-mapped behavior and validity of low or scaled addresses.
- Pointer ownership, lifetime, and dependency-mediated restoration.
- Faults, exceptions, interrupts, and non-local transfers.
- Effects of material excluded from the supplied reachable representation.

These uncertainties do not justify repairing the behavior into conventional buffer processing or initialization.

## Evidence

This contract uses only the supplied static representation and dependency map. No implementation access, execution, or runtime tests have been performed.

Established evidence supports access widths, displayed sampling and store order, retained-versus-fresh data dependencies, narrowing, unsigned field extraction, absence of visible validation or rollback logic, and unconditional terminal repetition.

Initialization or control intent is inference only. Trusted provenance is left to the publishing system.
