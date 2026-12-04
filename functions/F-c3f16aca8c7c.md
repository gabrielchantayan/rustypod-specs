<!-- Trusted provenance: F-c3f16aca8c7c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c3f16aca8c7c

## Purpose

F-c3f16aca8c7c performs a long finite prefix of indirect calls and explicit memory updates, followed by an unconditional repeating call-and-write sequence. The supplied static body does not establish an application-level purpose.

This contract describes established access patterns, selected value dependencies, named-global transitions, and terminal behavior. It is **not a complete enumeration of every call, access, and dependency in the finite prefix**. Unenumerated ordering and dataflow are explicitly classified as **documented_only** below.

Three evidence categories apply:

- **Established static evidence:** explicitly represented operations, widths, value dependencies, and control flow.
- **Inferred intent:** clearing and repeated field-like updates resemble initialization or configuration, but that interpretation is not required behavior.
- **documented_only:** unresolved semantics or coverage not independently enumerated here.

If all reached calls return normally and all explicit accesses complete, the represented function does not return.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | Opaque 32-bit value | No explicit reference in the body. |
| Second argument | Opaque 32-bit value | No explicit reference in the body. |
| Third argument | Pointer to 16-bit storage | Numeric address used in scaling, shifts, call arguments, and halfword destinations. |
| Fourth argument | Opaque 16-bit value | Source for repeated halfword writes. |

Absence of explicit references to the first two arguments does not prove that indirect dependencies cannot observe incoming machine state.

The third argument is not established as a conventional buffer. There is no visible length, bounds validation, or element traversal. Multiplying its numeric address is materially different from adding an array offset.

### Implicit inputs

Execution also depends on an incoming return-link-like value, an incoming byte used by early stores, named globals, computed-address byte and word reads, dependency results, and additional post-call machine values outside the nominal return interface.

The body explicitly contains **8-bit and 32-bit memory reads and 8-bit, 16-bit, and 32-bit stores**. It contains **no explicit 16-bit memory read**. Additional dependency reads are unknown.

Some dependency results are represented as 64-bit quantities whose low and high 32-bit portions are consumed separately. This does not establish whether the actual interface returns an integer, a pair, or other machine state.

### Outputs and preconditions

No explicit return value, status code, output length, or normal return is visible.

A reached execution prefix requires executable indirect targets and readable or writable destinations at their represented widths. Alignment, address-space interpretation, calling convention, and required incoming machine state must be supplied by the environment. These are preconditions, not validations performed by the function.

## Behavior

### Arithmetic and access interpretation

Byte and halfword stores retain the low eight and sixteen bits, respectively. Word operations are represented with 32-bit values. Unsigned right shifts operate on the unsigned bit pattern.

Signed left shifts, signed multiplication overflow, and pointer-to-integer conversions do not establish a portable overflow rule. Address formulas below describe the represented numeric transformations; execution near overflow requires the actual machine arithmetic.

All offsets are byte offsets. Repeated writes remain separate observable accesses, even when their final contents coincide.

### Early calls and masked branch

The initial indirect target depends on incoming return-link-like state. Subsequent targets are generally formed from embedded code-reference values and fixed displacements.

The early call region repeatedly forwards call results shifted left two bits. Some calls receive two copies of a result shifted left fourteen bits. Seven explicit byte stores occur across this extended region: six use a call result shifted left three bits as destination, and one uses a result shifted left twenty-three bits. Each stores the implicit incoming byte.

At the branch-controlling point:

1. A 32-bit dependency result becomes available.
2. `_FUN_08809894` is read and captured.
3. The incoming byte is stored at the result shifted left three bits.
4. The conditional subsequence is selected when the result’s low thirty bits are zero.

Thus the condition admits zero, 0x40000000, 0x80000000, and 0xC0000000. It is not a full-word zero test.

On the taken path, calls intervene before the captured `_FUN_08809894` value, shifted left two bits, is passed onward. Changes to that global during those calls do not replace the captured value.

Both paths reach a common continuation, but the first continuation target depends on the path-specific target-bearing state. A shared continuation does not establish an identical first target on both paths.

The individual early call identities, intervening call counts outside the specifically described subsequences, and full argument/result chain remain **documented_only unenumerated coverage**.

### Argument-derived halfword updates

Let **P** be the third argument’s numeric address. The represented saved pointers used here originate from that argument.

After preceding calls, the function writes:

- The fourth argument at 2P.
- The low sixteen bits of P shifted left fifteen bits at P.
- Eight ordered pairs at 128P and 64P.

In the first pair, 128P receives the fourth argument and 64P receives the truncated fifteen-bit-shifted value. In the next three pairs, 128P receives the fourth argument and 64P receives the low sixteen bits of P shifted left seven bits. In the final four pairs, 128P receives zero and 64P receives that same truncated seven-bit-shifted value.

No halfword is visibly read from P before these stores.

### Named-global clearing milestones

Global names identify visible accesses, not semantic roles or ownership. Overlapping storage may make apparently separate symbols alias.

Immediately after the argument-derived group, `iRam0881b084` has three separately represented word reads:

- The first is captured for later scaling.
- The second determines a destination at thirty-two times its value.
- The third determines the first zero-halfword destination, at sixty-four times its value.

The first zero store uses the third read; the next uses the destination formed from the second read. Four further zero-halfword stores use the first captured value, alternating between factors 1,048,576 and 524,288. No dependency call intervenes among these reads and stores.

The body then contains **five distinct explicit clears of `_Reset`**, in this order:

| Clear | Position and intervening behavior |
|---|---|
| First | After the six zero-halfword stores derived from `iRam0881b084`. |
| Second | After four intervening dependency calls. Their visible arguments include four zeros and, later, two zeros. |
| Third | After eight more calls, including forwarding of a result shifted left eight bits and subsequent result-dependent argument groups. |
| Fourth | After the long dependency-driven halfword region, ending with repeated clears at scaled addresses derived from a captured numeric base. |
| Fifth | After another call region and twelve halfword zero stores whose destinations are literally zero under the represented dataflow. |

No explicit `_Reset` read is shown. The five clears are not one persistent invariant: dependencies or aliasing accesses may modify overlapping storage between them. The symbol’s exact physical storage width is not independently declared in the supplied body.

### Dependency-driven middle region

Between these milestones, calls produce values used in halfword writes through scaled and masked addresses. Typical destinations combine a numeric base with its low twenty-four bits shifted right fourteen places. Other destinations combine a fresh call result with a scaled earlier value.

The region includes separate consumption of low and high 32-bit portions of represented 64-bit results, repeated writes, and stores using additional post-call machine values.

Following the fifth `_Reset` clear, a call-produced pointer receives zero halfwords at twice its numeric address and at the pointer itself. Later groups write zeros through additional post-call pointer values, with repeated pairs in several groups.

The individual middle-region call/access ordering and complete result-to-address relationships are **documented_only unenumerated coverage**. These are limitations of this contract’s enumeration, not a claim that the represented accesses lack ordering.

### `_NotUsed`: initial assignment and first capture

After the final group of post-call-pointer clears, `_NotUsed` is assigned an expression whose source is explicitly zero. Its represented assigned value is therefore zero.

A long byte/word update region follows. Later, after a call-result-dependent word store, `_NotUsed` is read and captured. Multiple calls then intervene before a word destination formed from another result receives the captured value shifted left five bits.

That store uses the capture, not a fresh `_NotUsed` read. Neither the initial assignment nor the capture implies that the global remains zero throughout this region.

### Byte-mediated writes and word layouts

Many later stores obtain their destination by reading an unsigned selector byte and adding seventeen to its numeric value. These destinations range from seventeen through 272 inclusive under the literal address interpretation. No table base is added.

Store sources include zero, truncated shifted results, low bytes of word reads, and low bytes after unsigned right shifts by twenty-two bits. Calls commonly separate writes, and selectors are often reread. A later clear need not reach the earlier write’s destination.

Other visible access shapes include:

- Word reads and writes at computed bases plus twenty.
- Byte writes at computed bases plus one, seventeen, and twenty-eight.
- Word reads at offsets zero and four from record-like bases.
- Passing an address twelve bytes beyond a computed base to dependencies.

These offsets establish neither a complete structure layout nor field meanings, object sizes, or non-aliasing.

The many individual set/clear sequences, their target formulas, and their intervening calls are **documented_only unenumerated coverage**, except where independently specified below.

### Three `Reset_1` reads

There are three distinct explicit reads of `Reset_1`:

1. **Earlier zero-byte destination.** The first read supplies a numeric value; zero is stored at that value plus seventeen. Its value also supplies intervening call arguments and subsequent computed addressing.
2. **First byte write after the later `_NotUsed` clear.** A fresh `Reset_1` read selects the destination for the low byte of a captured `_NotUsed` value.
3. **Subsequent reread and capture.** After intervening calls, `Reset_1` is read again and captured. The low byte of that same `_NotUsed` capture shifted right twenty-two bits is stored at this newly selected value plus seventeen. The captured `Reset_1` value later supplies a word-read address at sixty-four times its value.

The second and third reads are not interchangeable. The third capture, not the second value, controls that later word addressing. The source uses address-bearing values from this symbol; its standalone storage declaration and physical width are not supplied.

### Three `_DAT_00000044` reads

The three named word reads occur at separate milestones:

1. A word-derived quantity is captured, then byte value eight is written at a computed base plus seventeen. `_DAT_00000044` is then read as an argument to the next dependency call.
2. After that call and further calls, byte value five is written at the same computed base plus seventeen. `_DAT_00000044` is freshly read for the following call.
3. Much later, after additional calls and memory updates, `_DAT_00000044` is read as the source of a word store at eight times a fresh result plus twenty.

The three reads need not return equal values. The first two are separated by calls and by the byte transition from eight to five.

A later computed word read at a reduced value plus sixty-eight is a separate access. Its textual offset does not justify treating it as another named `_DAT_00000044` read.

### `_NotUsed`: later clear, capture, and fresh destination read

The later sequence explicitly distinguishes retained data from freshly read state:

1. `_NotUsed` is cleared.
2. Five calls occur, followed by a zero word store at four times a result plus twenty.
3. `_NotUsed` is read and captured.
4. Further calls intervene before the second `Reset_1` read selects the first late byte destination. The stored byte comes from this capture.
5. More calls intervene before the third `Reset_1` read selects the next byte destination. The stored byte comes from the same capture shifted right twenty-two bits.
6. After further calls, a word is read at sixty-four times the third `Reset_1` capture. A word store at four times that word plus twenty writes the word itself.
7. `_NotUsed` is **freshly read**, multiplied by 33,554,432, and retained as a destination base.
8. Calls intervene before the previously read word is stored at that retained base plus twenty.

The two post-clear `_NotUsed` reads have different roles. The first supplies retained byte data and call arguments; the second supplies a destination calculation. Calls and potentially aliasing writes separate them. Neither can be replaced with the earlier clear or with the other read.

### Final shared update and terminal loop

A later unsigned dependency result is shifted right eighteen bits and assigned to `_SupervisorCall`. A following call receives three copies of that shifted value. Subsequent calls and memory updates precede the terminal loop.

Immediately before the loop, a result shifted left two bits is retained. A byte read from literal address one selects a destination plus seventeen, where the low byte of the shifted result is written.

Each loop iteration contains:

- Five calls before the next selector read. The leading call receives the current shifted argument and the previous selector shifted left eighteen bits; the fifth provides a result.
- A fresh byte read from address one and a byte store at its value plus seventeen.
- Five further calls. The first receives the preceding result shifted left two bits; the last supplies the next iteration’s shifted argument.

The leading indirect target is inherited from preceding target-bearing state; its first-entry value need not match its later-iteration value.

The first loop-body byte store uses the initial shifted result, logically shifted right twenty-two bits and truncated to a byte. Its separate retained source is then set to zero. Every later loop-body store therefore writes zero. The call-argument value continues to be refreshed independently.

No loop exit or normal return is represented.

## Side effects

Explicit effects include byte, halfword, and word writes; byte and word reads; named-global accesses; and indirect invocations.

Ordering matters when accesses alias, select later destinations, address devices, or are observed by dependencies. The specified repeated stores must not be collapsed into final-memory requirements. Ordering between separate represented operations does not establish an evaluation order for every pair of operand reads within one expression.

No allocation, release, ownership transfer, or lifetime guarantee is established. Dependencies cannot be assumed to preserve globals, retain pointers, release storage, or leave argument-addressed memory unchanged.

There is no visible error status, rollback, cleanup, or recovery path. A faulting access or nonreturning dependency prevents later operations from being reached. Earlier effects are not visibly undone.

## Dependencies

**F-unknown-01** denotes the unresolved indirect-dependency set. It is an opaque collective identifier, not a claim that calls share one target or signature.

Visible call uses include opaque arguments, scaled addresses, captured globals, 32-bit results, split 64-bit results, and additional post-call machine state.

Dependency positions are preserved only in the specifically enumerated subsequences and milestones above. The summarized early and middle regions do not provide a complete invocation trace. Individual target identities, calling conventions, side effects, and unenumerated ordering/dataflow remain **documented_only**.

## Acceptance examples

These are conditional static consequences, not executed tests.

- **Masked condition:** results 0x00000000 and 0xC0000000 enter the conditional subsequence; result one skips it. The preceding byte store occurs in either case.
- **Halfword repetition:** with fourth argument 0x1234, 128P receives four 0x1234 halfword writes followed by four zero halfword writes, interleaved with the specified 64P writes.
- **Truncation:** under a bit-pattern interpretation, odd P produces 0x8000 when P shifted left fifteen bits is truncated to sixteen bits. This does not establish alignment validity.
- **Selector change:** a selector of ten directs a byte write to twenty-seven. A later reread returning twenty directs the next write to thirty-seven, not twenty-seven.
- **Captured `_NotUsed`:** if its post-clear capture is 0x00C00005, the two late byte sources are five and three. A later fresh read of two independently selects a destination base of 0x04000000 before adding twenty.
- **`Reset_1` reselection:** if the second read returns forty and the third returns sixty, the late byte destinations are fifty-seven and seventy-seven. Later word addressing uses sixty times sixty-four.
- **Global rereads:** if `_DAT_00000044` changes across intervening calls, each of its three named accesses uses the value available at that access.
- **Terminal stores:** an initial shifted value of 0x00C00000 produces three in the first loop-body byte store. Later loop-body stores produce zero while calls continue.

## Uncertainties

The following remain **documented_only**:

- Correctness of the recovered boundary and nominal interface.
- Actual calling convention, executable targets, and additional post-call results.
- Global storage declarations, overlap, ownership, and asynchronous mutation.
- Address validity, alignment, endianness, and ordinary-memory versus device interpretation.
- Signed overflow and address-width behavior not resolved by the representation.
- Fault handling, interruption, and dependency nontermination.
- Higher-level meanings of globals, offsets, and repeated operations.
- Individual call/access ordering and full dataflow explicitly marked unenumerated above.
- Behavior outside the supplied body.

Overlap warnings do not erase the established named accesses or their represented ordering. Recovery annotations concerning omitted regions limit completeness without supplying missing behavior.

## Evidence

This document independently uses the supplied static body as evidence. Prior prose, feedback, comments, and annotations are not behavioral authority.

Established evidence includes the masked branch, explicit access widths, five `_Reset` clears, the distinct `_NotUsed` captures and fresh read, three `Reset_1` reads, three named `_DAT_00000044` reads, repeated halfword stores, and unconditional terminal repetition.

Initialization-like intent is inferred, not established. No implementation access, dependency inspection, runtime execution, or runtime tests have been performed.
