<!-- Trusted provenance: F-fc92a22db34c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fc92a22db34c

## Purpose

F-fc92a22db34c performs an ordered sequence of indirect calls, computed-address memory accesses, and named-global updates, then enters an unconditional repeating sequence. No normal return path is represented.

Its application-level purpose is **documented_only**. Repeated clearing, scaled addresses, and byte-sized updates are consistent with initialization or device-state manipulation, but do not establish a device, protocol, reset operation, or successful initialized state.

This contract distinguishes:

- **Established static evidence:** accesses, dependencies, widths, and control flow explicitly represented in the supplied body.
- **Inferred intent:** interpretations that are not acceptance requirements.
- **documented_only:** unresolved behavior requiring dependency contracts, declarations, platform information, or execution evidence.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | 32-bit uninterpreted value | No explicit consumption in the body. |
| Second argument | 32-bit uninterpreted value | No explicit consumption in the body. |
| Third argument | Pointer to a signed 16-bit element; converted to a 32-bit numeric address | Direct write destination and basis for scaled addresses and call arguments. |
| Fourth argument | 16-bit uninterpreted value | Repeated opening halfword payload. |

The third argument is not used as a conventional array base. Multiplication of its numeric representation constructs absolute addresses rather than element offsets.

There is no explicit size, capacity, validation flag, cancellation input, or error-output argument.

### Implicit inputs

Execution also depends on incoming control-related machine state, an incoming 32-bit value, an incoming signed 16-bit value, shared storage, indirect-call results, and additional machine outputs left by calls.

Some results are represented as 64-bit containers whose lower and upper 32-bit portions have separate consumers. Additional outputs supply pointers or argument values outside the ordinary single-result interface.

The explicit signature therefore does not fully describe the represented interface. Whether these additional dependencies are intentional calling-convention state is **documented_only**.

### Outputs and preconditions

The declared result is void. No success result is established.

Conditional on all reached calls returning and all accesses succeeding, execution eventually remains in the terminal loop. Earlier nonreturning calls or faults can prevent that outcome.

Traversal requires executable indirect targets, valid calling conventions, readable sources, writable destinations, and support for the access widths and alignments involved. No checks enforce these conditions. A valid third-argument pointer alone is insufficient: computed destinations include unrelated addresses and explicitly zero-derived addresses.

## Behavior

### Arithmetic, widths, and layouts

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words and numeric addresses, and 64-bit result containers.

Stores retain the low destination-width bits. No saturation or range diagnostic is represented. Unsigned right shifts insert zeros. Extracting the upper 32 bits of a 64-bit result is independent of its lower 32 bits.

Signed left shifts and products occur throughout. Their overflow interpretation is unresolved. Statements below that depend on modulo-\(2^{32}\) arithmetic are explicitly conditional on a 32-bit bit-vector model; they are not unrestricted mathematical-integer claims.

Byte order, unaligned-access support, and hardware ordering are **documented_only**.

Visible displacement relationships include byte accesses at offsets 1 and 17, word accesses at offsets 4 and 20, and a later byte write at offset 28. One record-like group reads words at offsets 0 and 4 and passes an address displaced by 12 to dependencies. These relationships do not establish a uniform record type: bases have different origins and scaling.

### Opening phase

Four indirect calls precede the first explicit store. The first target depends on incoming control-related state. Opening arguments include twice the third argument’s numeric address and an implicit 32-bit input shifted left by four. One call receives the doubled address in both displayed argument positions.

For this section, **P** means the third argument’s numeric address, **V** the fourth argument, and **H** the low 16 bits of the implicit signed halfword shifted left by five.

The opening phase performs 18 halfword stores:

| Ordered group | Required access order |
|---|---|
| Initial pair | V at 2P, then H at P. |
| First scaled pair | V at 128P, then H at 64P. |
| Three further pairs | Each writes V at 128P, then the low 16 bits of 128P at 64P. |
| Four final pairs | Each writes zero at 128P, then the low 16 bits of 128P at 64P. |

Repeated accesses remain distinct even when their values and destinations coincide. Aliasing does not introduce a skip condition. With P equal to zero, all 18 stores address zero, conditional on those accesses being supported.

The original halfword content at P is not read during this phase.

### Three-read shared-base clearing

Immediately afterward, the body represents **three separate reads** of a shared 32-bit address-base slot:

1. The first value is saved for the later large-scale destinations.
2. The second forms the destination scaled by 32.
3. The third forms the first destination scaled by 64.

All three reads precede this group’s stores. The halfword zero stores then occur at:

- 64 times the **third** read’s value;
- 32 times the **second** read’s value;
- 1,048,576 times the **first** read’s saved value;
- 524,288 times that same saved value;
- the preceding two large-scale destinations again, in the same order.

No indirect call separates the three reads. Nevertheless, they are not one snapshot. Equality requires an explicit stability assumption about the shared slot and its environment.

### Five explicit `_Reset` clears and intervening processing

The body contains five explicit assignments of zero to `_Reset`, at these ordered boundaries:

| Clear | Placement |
|---|---|
| First | After the shared-base clearing stores. |
| Second | After four indirect calls following the first clear. |
| Third | After eight further indirect calls consuming zero, shifted results, and returned values. |
| Fourth | After the extensive call-dependent halfword-processing phase and its final scaled clearing groups. |
| Fifth | After fourteen indirect calls and a group of twelve zero-derived halfword stores following the fourth clear. |

The storage declaration needed to establish the exact physical width of each named `_Reset` assignment is absent.

Between the third and fourth clears, indirect calls supply 32-bit values and split 64-bit results. These drive further calls and halfword destinations, including twice a base, the base itself, a masked-displacement address, 256 times a base, and a returned displacement added to that scaled base.

A recurring masked displacement retains the low 24 bits of a base and shifts them right by 14. Calls sometimes intervene between address derivation and the corresponding store.

Several bases are formed by a 16-position left shift. Under the 32-bit bit-vector model, their low halfwords are zero. Halfword payloads formed from these bases, including further left shifts by eight or ten, are consequently zero. One separately derived payload retains a single parity bit in bit 15, yielding either 0 or 32768.

After the fourth clear, explicitly zero local arithmetic remains zero through the represented local-value calculations. The resulting twelve halfword stores address zero under that model. This is not evidence that null-address writes are safe.

After the fifth clear, a returned pointer receives zero at twice its numeric address and then at the pointer itself. Four subsequent groups use additional call outputs: the first three each perform that pair twice; the last performs it once.

None of the five `_Reset` clears establishes lasting zero state. Calls, computed-address aliases, and overlapping global storage may change it.

### Initial `_NotUsed` write and byte-routing phase

After the final secondary-output halfword pair, `_NotUsed` receives an explicitly zero-derived value.

Subsequent processing interleaves indirect-call chains with word-state updates and byte routing. A recurring routing operation reads an unsigned byte, commonly at a computed base plus 1, then uses that byte’s numeric value as an absolute address basis for a byte store at displacement 17.

Such selector-derived destinations range from 17 through 272 inclusive. They are not full-width pointers loaded from the selector location. Other byte writes use direct bases plus 17 and are not constrained to that range.

Payloads include zero, narrowed shifted call results, and narrowed loaded words. Selector locations are read again after calls rather than treated as stable. Word writes at displacement 20 contain zero, saved values, loaded values, or scaled address-like values; the destination scale and payload scale need not match.

The **first `Reset_1` read** occurs during this routing phase, after an indirect-call chain. Its converted value directly selects the destination for a zero byte at displacement 17. That value also supplies later call arguments and, after further calls, the basis for a selector read at twice its value plus 1. This is a global read, not that later selector read.

### First `_NotUsed` read and direct byte transitions

Later, after a word-state store based on the upper half of a call result, the function performs the **first `_NotUsed` read**. It saves that value across seven indirect calls, then stores its 32-bit left-shift-by-five expression at a returned destination scaled by four plus 20.

The saved value is not refreshed at that store. A dependency’s intervening mutation of `_NotUsed` does not replace the retained payload source.

Further groups retain pointers across calls and dereference them afterward. These later loads observe memory at the actual read points, not when the pointer was obtained.

One retained pointer’s displacement-17 byte receives 8, followed by five indirect calls, then 5. Both writes are required.

The **first direct `_DAT_00000044` read** supplies the second argument of the first call after the write of 8. The **second direct read** supplies the second argument of the first call after the write of 5. The five calls between those reads may change the slot; equality is not established.

Later record-like processing performs additional word and selector reads, byte routing, and the distinct byte write at displacement 28.

### Later `_NotUsed` and `Reset_1` sequence

The following sequence occurs after that record-like processing:

1. `_NotUsed` is explicitly cleared again.
2. Five indirect calls execute.
3. Zero is written to a returned word-state destination scaled by four plus 20.
4. The **second `_NotUsed` read** supplies a saved unsigned 32-bit value.
5. Five further indirect calls execute.
6. The **second `Reset_1` read** supplies the direct address basis for a displacement-17 byte store containing the saved `_NotUsed` value’s low byte.
7. Nine indirect calls consume values including the saved value shifted left by two and shifted right by six.
8. The **third `Reset_1` read** supplies the direct basis for a displacement-17 byte store containing the low byte of the saved `_NotUsed` value shifted right by 22.
9. Five further indirect calls execute.
10. A word is read at **64 times the retained third `Reset_1` value**. That loaded word is stored at four times its own numeric value plus 20.
11. The **third `_NotUsed` read** forms a destination basis scaled by 33,554,432.
12. Five indirect calls execute before the previously loaded word is stored at that retained basis plus 20.

These are three distinct `Reset_1` reads and three distinct `_NotUsed` reads overall. The second and third `_NotUsed` reads follow its later explicit clear, but calls separate them from that clear and from each other.

The final scaled-address word read uses the retained third `Reset_1` value, not a fourth global read. Neither its value nor the saved `_NotUsed` values may be inferred from earlier accesses.

### Third direct word read and separate displaced read

Later, a call returns a 32-bit value used to select a word destination at eight times that value plus 20. The **third direct `_DAT_00000044` read** supplies the word stored there.

A masked derivative of the same returned value retains bits 20 through 29 as a value from 0 through 1023. After five indirect calls, a **separate word read at that derivative plus 68** supplies another word-state write at a newly returned destination scaled by four plus 20.

This displaced read is not generally another direct read of `_DAT_00000044`. Its address ranges from 68 through 1091 under the stated unsigned derivation. It coincides with address 68 only when the derivative is zero; even then, it remains a separate read after intervening calls.

### Final shared update and terminal loop

A later unsigned call result is shifted right by 18 and assigned to `_SupervisorCall`. The derived local value ranges from 0 through 16383; its subsequent unsigned right shift by 19 is necessarily zero. This arithmetic fact does not establish that dependencies preserve `_SupervisorCall`.

Further selector clears and word-state writes precede the loop.

Immediately before loop entry, a call-dependent value is shifted left by two. A selector byte is read from address 1, and the shifted value’s low byte is stored at selector plus 17. That shifted value is retained for the first iteration.

Each iteration contains two chains of five indirect calls. Between the chains, the selector at address 1 is reread and the low byte of the retained value shifted right by 22 is written at selector plus 17.

After the second chain, a fresh result shifted left by two supplies arguments for the next iteration, but the retained middle-store payload source is explicitly set to zero. Thus the first middle store may be nonzero; all subsequent middle stores write zero.

There is no represented exit, timeout, cancellation check, or backoff.

## Side effects

Direct effects include byte, halfword, and word stores at computed destinations, plus the named-global assignments described above. Indirect effects cannot be bounded without dependency contracts.

Access ordering is significant:

- Repeated identical stores remain separate accesses.
- Distinct global reads must not be collapsed into one saved value.
- Saved values remain the specified consumers’ sources across calls.
- Delayed pointer dereferences remain delayed.
- Computed accesses may alias globals, earlier destinations, or other access widths.

Where one store expression requires both a selector read and an independent payload read, their mutual machine-level order is **documented_only** unless separate sequencing is represented. Both precede the store.

No lock, atomic operation, synchronization protocol, or hardware barrier is established.

No identifiable allocation or release operation appears. Passing an address does not establish ownership transfer; receiving one does not establish allocation, exclusive access, lifetime, or a release obligation. Unknown dependencies must not be assumed to preserve globals or to own or release memory.

There is no visible validation, error result, recovery, rollback, or cleanup path. Faults and nonreturning dependencies can leave earlier writes in effect. The operation is not transactional.

## Dependencies

The supplied mapping identifies only **F-fc92a22db34c**. No dependency target has an established opaque function ID. Unresolved indirect calls therefore remain **documented_only**, rather than being assigned invented function identities.

Established dependency properties are:

- The first target depends on incoming control-related state.
- Subsequent targets use represented control constants and displacements.
- Calls have varying displayed argument counts.
- Consumers use 32-bit results, split 64-bit results, and additional machine outputs.
- Returned addresses generally receive no validation.

Similar call shapes do not establish target identity or interchangeable contracts. Termination, reentry, global preservation, memory validity, and ownership effects are unknown.

## Acceptance examples

These are conditional static criteria, not execution reports.

1. **Opening preservation.** If calls return and destinations are writable, the opening phase performs all 18 halfword stores. With V equal to 43981, all five V stores retain that pattern; the last four stores at 128P write zero.

2. **Three distinct shared-base values.** If the first, second, and third shared-base reads yield 1, 2, and 3, respectively, the zero-store destinations are 192, 64, 1048576, 524288, 1048576, and 524288. Substituting one snapshot changes behavior.

3. **Null aliasing.** With P equal to zero and supported halfword accesses at zero, all opening stores occur at zero. A final zero does not justify omitting preceding accesses.

4. **Saved `_NotUsed` value.** If its first read yields 3, a later dependency changes the global to 9, and the represented shift is valid, the associated word payload remains 96, not 288.

5. **Fresh `Reset_1` destinations.** If its second and third reads convert to 100 and 200, the associated direct byte writes target 117 and 217. The later scaled word read uses address 12800 even if a dependency subsequently changes the global.

6. **Separate direct and displaced reads.** If the late masked derivative is 2, the displaced word read addresses 70, not 68. Its value is not required to equal the third direct `_DAT_00000044` read.

7. **Selector routing.** A selector value of 255 routes the byte store to 272. A payload of 291 narrows to 35.

8. **Loop transition.** If the first retained value is 4194304, the first middle byte payload is 1. Later middle payloads are zero, with fresh selector reads each iteration.

9. **Noncompletion.** If all calls return and accesses succeed, a normal return contradicts the terminal control flow.

## Uncertainties

The following remain **documented_only**:

- Actual ABI and completeness of explicit and implicit inputs.
- Indirect-target identities and contracts.
- Signed overflow and signed-shift interpretation.
- Byte order, alignment, and low-address accessibility.
- Exact declared widths and signedness of named globals, particularly `Reset_1`.
- Global overlap, including effects of computed-address writes.
- Whether storage is ordinary memory, device-backed, aliased, or invalid.
- Dependency effects on globals, addressed objects, ownership, and execution control.
- Concurrency, asynchronous mutation, and hardware visibility.
- Completeness implications of reported omitted unreachable regions.
- Application meaning of status values and repeated clears.

Initialization or reset intent is inferred only. No successful reset or stable final state is established.

## Evidence

This contract uses only the supplied static body. No runtime tests have been performed.

The access structure establishes three shared-base reads with distinct consumers, five `_Reset` clears, the two `_NotUsed` writes and three reads, three `Reset_1` reads, three direct `_DAT_00000044` reads, and the separate computed-address word read displaced by 68.

The supplied annotations report overlapping global symbols and omitted unreachable regions. These limit interpretation; they do not independently establish runtime behavior, a verified memory map, or dependency semantics.
