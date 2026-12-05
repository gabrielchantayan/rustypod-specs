<!-- Trusted provenance: F-64c9a5ca5ca1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-64c9a5ca5ca1

## Purpose

F-64c9a5ca5ca1 performs an ordered series of indirect calls and mixed-width memory accesses, then enters unconditional repetition containing further calls and byte writes. No application-level purpose is established.

The destinations are not an established buffer. They include numerically scaled argument addresses, dependency-produced addresses, global-derived addresses, low absolute addresses, and address zero.

If execution reaches the terminal repetition and all subsequent calls and accesses complete normally, the function does not return.

**Terminal-seed evidence:** In the supplied body, the retained terminal address seed is explicitly assigned zero and is not subsequently reassigned. Consequently, the represented terminal selector address is 1. The requested correction asserts a later assignment of 0x08825e8d, but that assignment is not present in the supplied body. This contract distinguishes that unsupported assertion from established source evidence; the alternative address calculation appears conditionally below.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit consumption in the supplied body. |
| Second | Opaque 32-bit value | No explicit consumption in the supplied body. |
| Third | Pointer in a represented 32-bit address domain, nominally addressing a signed 16-bit element | Used numerically to form addresses and dependency arguments. |
| Fourth | Opaque 16-bit value | Written repeatedly during the opening stores. |

For this contract, **P** means the numeric address supplied by the third argument, and **V** means the fourth argument. These are specification notation.

Expressions such as 2P and 128P describe numeric address transformations, not offsets within a known allocation.

### Implicit inputs

The body also consumes:

- Incoming control state used to form the first indirect target.
- An incoming 32-bit machine-state value.
- An incoming signed 16-bit machine-state value.
- Memory contents.
- Five global locations, designated **G1–G5**.
- Indirect-call results, including represented result halves and auxiliary register outputs.

The explicit arguments alone do not determine execution.

### Outputs, errors, and preconditions

The represented interface has no return value. The body contains no ordinary return, success flag, error code, or progress result.

Outputs consist of explicit memory writes and whatever effects the dependencies produce.

Each reached memory access must be supported by the execution environment, and each reached indirect target must be callable under the actual ABI. Merely providing a writable 16-bit object at P does not satisfy these requirements.

No explicit null, bounds, alignment, permission, or dependency-result validation is represented. There is no represented recovery or rollback when an access fails or a dependency does not return.

## Behavior

### Arithmetic and event interpretation

Explicit accesses have widths of 8, 16, or 32 bits. Some dependency results are represented as 64-bit quantities, with their lower and upper 32-bit halves consumed separately. This does not establish an external 64-bit return convention.

Byte stores keep the low eight bits. Stores of 16 bits keep the low 16 bits. Right shifts applied to unsigned 32-bit values are logical.

Addresses are generally formed through represented 32-bit integer operations. Signed overflow, signed left shifts, integer-to-pointer conversions, and address wrapping require target semantics not supplied here. Address formulas therefore describe the represented transformations; they do not establish unrestricted mathematical arithmetic or universally valid accesses.

Repeated accesses are separate events, including when address and value coincide. Dependency effects, overlapping destinations, concurrent changes, or read-sensitive memory may distinguish them. A retained capture is not implicitly refreshed by later changes to its original source.

The ordering below is the ordering represented by the supplied body. Machine-level ordering guarantees are not independently established.

### Opening calls and 18 stores

Four indirect calls occur before the first explicit memory store:

1. A call receives 2P and the incoming 32-bit machine-state value shifted left by four.
2. A call has no explicitly represented arguments.
3. A call receives 2P twice.
4. Another call has no explicitly represented arguments.

The first target depends on incoming control state. Subsequent opening targets are formed from fixed represented control locations.

Define **S** as the narrowed 16-bit result of shifting the incoming signed 16-bit machine-state value left by five. Define **T** as the narrowed 16-bit result of shifting P left by seven.

The opening stores are all 16-bit events:

| Sequence | Events |
|---|---|
| Initial pair | V at 2P, then S at P |
| Following pair | V at 128P, then S at 64P |
| Three further pairs | V at 128P, then T at 64P |
| Final four pairs | Zero at 128P, then T at 64P |

There are 18 stores in total. No explicit load of the nominal element at P precedes them. Aliasing does not remove events from this trace.

### G1 captures and six clearing stores

Three evaluations of G1 precede the next explicit store, with no intervening indirect call. Call their values **A**, **B**, and **C**, in evaluation order.

Six 16-bit zero stores then target:

1. 64C.
2. 32B.
3. 1,048,576A.
4. 524,288A.
5. 1,048,576A.
6. 524,288A.

The last four destinations reuse A. The body does not establish that the three evaluations yield equal values.

### G2 assignments and dependency-derived stores

G2 receives five explicit zero assignments before the byte-oriented region. Its declared storage width is unavailable.

Their positions are:

- After the six G1-derived clearing stores.
- Twice within the following dependency-call chains.
- After a later derived-address clearing sequence.
- Immediately after the twelve address-zero stores described below.

The intervening indirect calls consume zeros, retained outputs, result halves, and shifted values. Several address seeds come from upper 32-bit result halves shifted left by 16. Represented argument shifts include 2, 8, 16, 18, 19, 21, 25, and 28 bits.

The 16-bit updates use destination forms including:

- Twice a derived seed.
- A seed plus its low 24 bits logically shifted right by 14.
- The seed itself.
- 256 times a seed.
- That scaled address plus a dependency-produced offset.

Stored values include zero, narrowed shifted seeds, and values retained from earlier call groups. Repeated structural forms do not establish common callees, common object types, or interchangeable events.

Later, the low 24 bits of a seed, logically shifted right by eight, produce another address. Stores target twice that derived address and then the address itself. Additional pairs target twice the preceding seed and then that seed.

Four subsequent 16-bit zero stores alternate between 8,388,608 and 4,194,304 times the preceding seed’s upper 16 bits.

### Twelve address-zero stores and auxiliary destinations

A later region explicitly sets retained arithmetic values to zero. Those retained values are not reassigned during the intervening calls.

The resulting twelve consecutive 16-bit stores all write zero at address zero. The fifth explicit G2 zero assignment follows immediately.

These accesses do not establish that address zero is usable or that execution can reach this point. Omitting the stores because they repeat would change the represented behavior.

A subsequent dependency result supplies another address. Two 16-bit zero stores target twice that address and then the address itself.

Four further groups use auxiliary output-register address seeds:

- Each of the first three groups contains four zero stores, alternating twice its seed and its seed.
- The fourth contains two zero stores, at twice its seed and then its seed.

The validity and ABI interpretation of these auxiliary outputs are unresolved.

G3 then receives its first explicit zero assignment. That event does not establish the values returned by later G3 reads.

### Byte selectors and field accesses

The byte-oriented region interleaves indirect calls, byte stores, and 32-bit accesses.

A recurring selection rule reads an unsigned byte and writes at the absolute numeric address obtained by adding 17 to that byte. For example, selector 200 chooses address 217.

The selector is not a pointer-table index. No additional pointer load is implied. These selected destinations range from 17 through 272; direct base-relative and G4-derived destinations are not subject to that bound.

Selectors are read again after intervening calls. Some rereads use different computed source addresses. Consequently, a clearing write need not target the destination of an earlier value write.

Observed relative access forms include:

| Byte offset | Represented use |
|---:|---|
| 0 | 32-bit base-field read |
| 1 | Unsigned byte selector read or direct byte store |
| 4 | 32-bit value read |
| 12 | Address passed to dependencies |
| 17 | Byte store |
| 20 | 32-bit field load or store |
| 28 | Direct byte store |

This table does not establish a shared record type, allocation extent, or stride.

The 32-bit stores carry zeros, selector values, scaled addresses, loaded values, and transformed dependency outputs. Some direct-write sequences store the same narrowed byte first at base plus 17 and then at base plus 1.

A retained direct byte destination receives 8 and later 5. Exactly five indirect calls separate these writes: the call consuming the first direct address-68 read, followed by four more calls. The second direct address-68 read occurs after the write of 5.

### Three G3 captures

There are three explicit G3 reads.

**First capture.** After the first G3 zero assignment and an intervening region, a dependency-derived 32-bit field store precedes the first G3 read. The captured value survives seven indirect calls. Its value shifted left by five is then stored at four times a later dependency result plus 20.

The capture is not established as zero.

**Second capture.** Much later, G3 receives its second explicit zero assignment. Five calls and a dependency-addressed 32-bit zero store occur before the second G3 read.

This captured 32-bit value supplies:

- Its low byte to the destination derived from the second G4 read.
- Its value shifted left by two to a dependency argument.
- Its unsigned value logically shifted right by six to another argument.
- Its unsigned value logically shifted right by 22, narrowed to a byte, to the destination derived from the third G4 read.

Intervening dependency effects and possible overlap prevent propagation of the preceding global zero assignment into this capture.

**Third capture.** After the third G4 read and five further calls, a 32-bit load occurs at 64 times that retained G4 value. Call the loaded value **L**.

L is stored at 4L plus 20. G3 is then read for the third time. Multiplying that capture by 33,554,432 produces a retained destination base. After five calls, L is stored at that base plus 20.

Neither L nor the destination base is refreshed during those calls.

### Three G4 captures

Exactly three explicit G4 reads appear. Designate them **R1**, **R2**, and **R3** in read order.

R1 is captured before the second G3 zero assignment. It supplies:

- An immediate zero-byte destination at R1 plus 17.
- The first, second, and fourth arguments of a later dependency call, after five calls and another selected-byte write.
- A later argument shifted left by two.
- After further calls, the selector-read address 2R1 plus 1.

R2 is captured after the second G3 capture and five further calls. The destination R2 plus 17 receives the low byte of that G3 capture.

R3 is captured after nine further calls. The destination R3 plus 17 receives the narrowed logical-right-shift-by-22 value of the second G3 capture. R3 then survives five calls and supplies the load address 64R3 that produces L.

The three captures need not agree. The load producing L uses retained R3, not another G4 read.

### Address-68 reads and separate indexed read

Three direct 32-bit reads from absolute address 68 appear:

| Read | Consumer and ordering |
|---|---|
| First | Occurs after the byte write of 8; supplies the second argument of its consuming call. |
| Second | Occurs after that consuming call, four further calls, and the byte write of 5; supplies the next call’s second argument. |
| Third | Occurs much later; supplies a 32-bit store at eight times a dependency result plus 20. |

For the first consuming call, its first and third arguments share a previously loaded base value shifted left by ten. For the second, the first argument is the final intervening dependency result shifted left by two.

Let **D** be the unsigned 32-bit result used to form the third direct-read destination. The freshly read value is stored at 8D plus 20.

An index **J** is formed by taking D’s low 30 bits and logically shifting right by 20. Thus J ranges from zero through 1,023.

After five calls, a separate 32-bit read uses address 68 plus J. Its value is stored at four times a later dependency result plus 20.

If J is zero, this indexed read numerically coincides with address 68 but remains a separate read event.

### G5 and terminal repetition

G5 receives an unsigned 32-bit dependency result logically shifted right by 18. The assigned value is between zero and 16,383.

Another result later undergoes the same shift. Shifting that bounded result right by 19 yields zero. The following region includes zero-derived arguments and 32-bit field stores, as well as other dependency-derived writes.

Define **K** as the retained terminal selector-address seed and **Q** as the represented address 32K plus 1.

In the supplied body, K is assigned zero before the final field-update and call sequences. No subsequent assignment changes that retained value before or within repetition. The represented selector address is therefore Q = 1.

Immediately before repetition:

- A distinct unsigned selector-byte read occurs at Q.
- A dependency result shifted left by two supplies the low byte written at selector plus 17.
- That shifted 32-bit value is retained as the first pass’s write source.

Each terminal pass contains:

1. Five indirect calls.
2. A fresh unsigned selector-byte read at Q.
3. A byte store at the newly read selector plus 17.
4. Five further indirect calls.
5. Formation of the next pass’s first argument from the last dependency result shifted left by two.

The first pass’s byte value is the retained unsigned 32-bit source logically shifted right by 22, narrowed to eight bits. At the end of the pass, the retained write source becomes zero. Every later pass therefore writes zero.

The selector read during a pass, shifted left by 18, supplies the second argument of the next pass’s initial call. The separate pre-loop selector supplies that argument for the first pass.

The selector source address is retained, but its contents are freshly read. There is no termination condition, counter limit, required delay, or ordinary return.

## Side effects

Explicit writes affect 8-, 16-, and 32-bit destinations derived from arguments, incoming state, globals, memory loads, and dependency outputs.

Effects completed before a fault or nonreturning dependency are not rolled back. Repeated writes are not established as idempotent.

No disjointness guarantee exists among G1–G5, computed destinations, and low-address memory. An explicit global assignment establishes its value at that event only. Dependencies and overlapping writes may alter it before a later capture.

No allocation or release operation is explicitly identifiable. This does not imply that dependencies allocate nothing, retain no addresses, or release no resources.

Ownership transfer, borrowing duration, exclusivity, and lifetime obligations are **documented_only**. No synchronization, atomicity, thread-safety, reentrancy, cleanup, or explicit error-reporting protocol is established.

## Dependencies

**F-U001** designates the unresolved indirect dependency set. This opaque designation does not identify a single callee or imply that separate call sites share a target.

Targets derive from incoming control state or fixed represented control locations. Represented arguments include numeric addresses, shifted values, zeros, retained captures, and result halves.

Calls without explicitly represented arguments are not necessarily argument-free under the actual ABI.

Consumed outputs include 32-bit values, paired 32-bit halves, and auxiliary address-bearing register outputs.

Calling conventions, valid argument domains, memory effects, global mutations, ownership effects, failure behavior, and termination are **documented_only**. Dependencies are not assumed to preserve globals or to allocate, retain, or release memory in any particular way.

## Acceptance examples

These are conditional static deductions, not executed tests. Each assumes the relevant events are reached, dependencies return, arithmetic has the required interpretation, and accesses succeed.

1. **Opening trace.** All 18 opening stores occur in the stated order. Matching final memory without preserving those events is insufficient.

2. **Distinct G1 reads.** If A = 1, B = 2, and C = 3, the six clearing destinations are 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288.

3. **Opening aliasing.** If P = 0, every opening destination is zero. All 18 events remain present. The final opening value is zero because T is zero.

4. **Selector interpretation.** Selector 200 chooses address 217. Successive selector reads yielding 10 and 20 choose addresses 27 and 37; the later event cannot automatically reuse the earlier destination.

5. **Retained first G3 capture.** A capture of 3 supplies 96 to its later shifted field store, even if G3 changes during the seven intervening calls.

6. **Independent G4 captures.** If R1 = 6, R2 = 4, R3 = 9, and the second G3 capture is 4,194,305, the direct zero-byte destination is 23. The later value-byte stores both carry 1, at addresses 21 and 26. The retained-R3 load uses address 576.

7. **Retained L and destination.** If L = 3 and the third G3 capture is 2, the immediate field store writes 3 at address 32. The later retained-base store writes 3 at 67,108,884.

8. **Byte-state transition.** A first address-68 read yielding 11 supplies 11 as its call’s second argument. Four additional calls precede the write of 5. A subsequent address-68 read yielding 22 supplies 22 to its own consuming call.

9. **Indexed retention.** If D = 4,194,304, the third direct-read value is stored at 33,554,452 and J = 4. After five calls, the indexed read uses address 72. If it yields 44 and the destination-producing result is 10, the following store writes 44 at address 60.

10. **Terminal seed and fresh reads.** For the supplied body, K = 0, so the initial selector read and every per-pass reread use address 1. An initial selector of 10 followed by a first-pass selector of 20 produces destinations 27 and 37. Separately, if a different body established K = 0x08825e8d, wrapping 32-bit arithmetic would give Q = 0x104bd1a1. That alternative seed is not established here.

11. **Bounds and continuation.** An unsigned result of 4,294,967,295 assigns 16,383 to G5. After the first completed terminal pass, all subsequent terminal byte writes carry zero, with destinations determined by fresh selector reads.

## Uncertainties

- **documented_only — revision evidence mismatch:** The requested correction describes a nonzero terminal-seed assignment absent from the supplied body. The body instead establishes an unchanged zero seed. The asserted nonzero assignment cannot be treated as static evidence.
- **documented_only — execution fidelity:** Actual function boundaries and machine-level control flow are not independently verified. Embedded reconstruction warnings do not independently establish behavior.
- **documented_only — ABI:** Incoming machine state, auxiliary outputs, argument counts, and paired-result conventions require target ABI evidence.
- **documented_only — arithmetic:** Signed shifts, overflow, pointer conversions, and wrapping require target semantics. The alternative nonzero terminal-address calculation specifically assumes wrapping 32-bit arithmetic.
- **documented_only — memory:** Permissions, alignment, byte order, low-address validity, hardware effects, global storage widths, and overlap relationships remain unresolved.
- **documented_only — dependencies and ownership:** Dependency implementations and behavioral contracts are unavailable.
- **documented_only — concrete execution:** Dependency outputs and evolving memory are needed to instantiate the full trace. This does not make established capture order or call counts unknown.
- **Inferred intent:** Initialization, configuration, and dispatch are possible interpretations, not established requirements.

## Evidence

This contract uses static examination of the supplied body. The prior draft, reviewer feedback, and embedded comments are not independent behavioral authority.

Established relationships include the opening 18 stores; three G1 evaluations; five G2 clears; twelve address-zero stores; three G3 captures; three G4 captures and their retained consumers; three direct address-68 reads; a separate indexed read; and unconditional terminal repetition.

For the terminal seed, the supplied body explicitly establishes zero before the final call sequences. Tracing subsequent assignments shows no replacement of that retained seed. Both the pre-loop selector and each per-pass selector use the represented address 32K plus 1. The body therefore supports K = 0 and Q = 1, not the nonzero seed asserted by the feedback.

The calculation from 0x08825e8d to 0x104bd1a1 is valid conditionally under wrapping 32-bit arithmetic; it does not establish that seed’s presence in this body.

No implementation access, runtime execution, smoke run, or tests were performed. The acceptance examples describe conditional static consequences, not observed target behavior.
