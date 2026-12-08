<!-- Trusted provenance: F-976ad3aa7ce1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-976ad3aa7ce1

## Purpose

F-976ad3aa7ce1 is represented as a state-mutating, call-intensive operation whose visible execution repeatedly transforms 32-bit values, performs byte and word accesses at computed addresses, and invokes dependencies. The supplied representation ends in an unconditional infinite loop. It establishes neither a normal return nor a completed result.

No application-level purpose is established. In particular, the evidence does not justify describing the operation as initialization, decoding, allocation, cleanup, or device control. Repeated offsets and scaled addresses suggest structured state manipulation, but that interpretation remains inferred intent rather than a behavioral guarantee.

This contract distinguishes:

- **Established static evidence:** operations and ordering explicitly present in the supplied representation.
- **Conditional interpretation:** consequences of those operations under a 32-bit machine-bit interpretation, valid memory accesses, and dependencies returning normally.
- **documented_only:** behavior that cannot be established from the available evidence.

The representation carries warnings about invalid instruction data, omitted unreachable regions, and overlapping global storage. Consequently, this is a conditional contract for the visible execution, not a claim that the original executable has been fully recovered.

## Interface

### Explicit inputs and output

The displayed interface has three 32-bit arguments:

| Input | Established use |
|---|---|
| First argument | No explicit use in the visible body. |
| Second argument | No explicit use in the visible body. |
| Third argument | Used in address arithmetic, masked to select a word-access region, and copied into stack-resident storage whose address is later passed to dependencies. |

The displayed result type has no return value. More importantly, no normal return appears in the visible control flow. A consumer must not interpret this as a terminating operation that merely omits a result.

The absence of explicit uses of the first two arguments does not prove that they are irrelevant to execution. The earliest calls have incompletely described interfaces, and argument-register behavior is not established.

### Additional execution state

The visible body consumes state beyond the three arguments:

- Several incoming register-carried values used as numeric operands, addresses, and stored data.
- An incoming return-link value used to derive the first indirect call target.
- Two additional stack-resident 32-bit values.
- A further register result exposed after a dependency call, without a recovered result contract.
- Mutable memory, including low-address byte storage and an overlapping global region.

These are effective prerequisites, not optional implementation details. The three explicit arguments alone are insufficient to determine the access trace.

### Widths and memory interpretation

The visible accesses comprise:

- Eight-bit loads and stores.
- Thirty-two-bit loads and stores.
- Dependency results represented as either 32-bit values or paired 32-bit halves of a 64-bit value.

Offsets are byte offsets. Repeated offsets include 0x01, 0x03, 0x11, 0x14, 0x1c, 0x24, 0x34, and 0x74.

No byte order is established for multi-byte memory. Alignment requirements and behavior on unaligned access are also unknown.

Unsigned masks and right shifts have clear bit-selection meanings. Arithmetic involving recovered signed operands, especially overflowing multiplication and left shifts, does not establish portable language semantics. Numeric examples below explicitly use 32-bit wrapping machine arithmetic where necessary.

### Preconditions

For the visible execution to progress:

- Each reached call target must be executable under the actual calling convention.
- Each reached read and write must be permitted by the execution environment.
- Dependencies must return to the visible continuation for later operations to occur.
- Incoming hidden state and stack storage must be valid for their uses.

There are no visible checks enforcing these conditions.

## Behavior

### Observable ordering

The operation interleaves dependency calls with memory accesses throughout. Calls are observable boundaries: they must not be treated as side-effect-free arithmetic helpers.

A sequence that writes a field, calls dependencies, and writes the same field again is not equivalent to a single final write. Dependencies may observe the intermediate value or modify memory used to select a later address.

Likewise, repeated byte-selector reads are distinct reads. Their values must not be presumed stable across intervening calls.

### Initial state writes and scaled destinations

The first visible dependency receives an incoming unsigned state value shifted right by four. Several subsequent indirect calls precede the first explicit stores.

The early memory effects include this relative order:

1. Store the low byte of an incoming numeric state value at offset 0x01 from an incoming base.
2. Store the upper 32-bit half of a dependency result at offset 0x34 from the numeric state value interpreted as an address.
3. Later, store the low byte of twice that numeric value to the same base-relative byte location.
4. Store four times a subsequent dependency result at offset 0x34 from the doubled numeric value.
5. Repeat byte and word updates using further dependency results and a destination based on four times the original numeric value.

Calls intervene between these groups. Some paired results contribute their upper half to a word store and their lower half, shifted left by two, to a subsequent call.

An early byte write explicitly targets address 0x01 rather than the incoming base plus 0x01. This distinction must be preserved. The evidence does not establish whether the low address is ordinary storage, mapped hardware, an execution-environment convention, or an artifact of incomplete recovery.

The body subsequently stores an incoming 32-bit value at a destination formed from sixteen times a dependency result plus 0x14. After intervening calls, it writes zero to that same computed destination.

### Self-referential and related word writes

A later dependency result supplies a scaled base equal to four times the result. The operation writes:

- That scaled base at its own offset 0x24.
- An earlier dependency-derived value shifted left by five at offset 0x14.

A second base is selected by masking the result to 30 bits and shifting right by 20. At this second base, the body later performs analogous writes at offsets 0x24 and 0x14.

The second base is in the range 0 through 1023. It is not shown as an offset within an allocated object. The contract therefore cannot replace these accesses with ordinary object-field updates.

### Conditional selection and third-argument addressing

The body computes a 32-bit address component from the third argument multiplied by 2²¹. Under wrapping arithmetic, only the argument’s low 11 bits contribute.

One explicit conditional tests whether the low 30 bits of a paired dependency result are nonzero:

- If nonzero, a retained working value is replaced by the top six bits of an incoming unsigned value, shifted left by ten.
- If zero, the prior working value remains selected.

That selected value is subsequently shifted right by five for a dependency argument. No success, error, or validity meaning is established for the condition.

The body also reads a byte at offset 0x01 from the third-argument-derived address, adds 0x11 to that byte value, and writes a byte at the resulting address. The initial stored value comes from the earlier 0-through-1023 base and is truncated to eight bits.

Later writes through this form store zero. Each occurrence rereads the selector byte.

### Third-argument-selected word region

Another address is derived by retaining the third argument’s low 11 bits and shifting them left by 16. This yields one of 2048 bases, ranging from zero to 0x07ff0000.

After intervening calls, the visible read order from this region is:

1. A 32-bit word at offset 0x08.
2. A 32-bit word at offset 0x10.
3. A 32-bit word at offset 0x00.

The word at offset 0x00 is multiplied by 1024 to form another address component. A byte read at that component plus 0x01 selects a destination byte at selector plus 0x11.

Successive stores through that selector-based form include:

- The low byte of the previously read offset-0x08 word.
- The low byte of that word shifted right by 22.
- A small value extracted from another shifted dependency result.

The offset-0x10 word is shifted right by five and then used in successive left-shift calculations supplied to dependencies and address formation. Intermediate results are not widened automatically. Their machine-width truncation matters.

A separate byte store uses a small extracted value plus 0x03 as its destination and a dependency-produced character shifted left by two as its data. Signed interpretation of that character is not established.

### Low-address state and later word relationships

The operation repeatedly reads the byte at address 0x01 and uses it to select a destination in the inclusive range 0x11 through 0x110.

Two particularly important writes are separated by calls:

- One writes the upper five bits of an additional stack-resident word through a selector captured from address 0x01.
- A later write rereads address 0x01 and stores the low byte of another stack-resident word through the newly selected destination.

The destinations need not match.

Subsequent phases establish several kinds of word relationships:

- A selector byte is widened and stored at a destination indexed by a dependency result.
- A related scaled base is stored at four times that selector plus 0x14.
- Dependency-selected destinations receive scaled earlier results.
- Some destinations at sixteen times a result plus 0x14 receive four times that result.
- Other destinations at four times a result plus 0x14 receive a retained earlier value.

These relationships are established as accesses, not as ownership links or a known data structure.

### Clearing and following offset-0x74 state

The body writes zero at offset 0x24 from a base derived from a widened selector multiplied by 2²¹. It then reads a 32-bit value at offset 0x74 from that base.

Using the value read as a further base, the body later:

- Writes zero at offset 0x24.
- Reads another 32-bit value at offset 0x74 for a dependency argument.

This resembles clearing state and following a link, but neither interpretation is proven. There is no demonstrated traversal loop, release operation, or reference-count policy.

Later phases store a dependency-produced low word at offset 0x74 from a small computed base and, after further calls, at offset 0x74 from another dependency-selected base.

### Masking, rereading, and overlapping storage

Further accesses combine 30-bit masks, logical shifts, fourfold or sixteenfold scaling, and stores at offsets 0x14 and 0x74.

The visible body also samples the low 32 bits of a global region located at address 0x3c. It writes that sampled value to the same retained destination twice, with calls between the stores. The second store uses the retained sample; it is not a new sample of the global region.

Later word loads occur after nearby word stores. Their values must be evaluated against the memory state at the actual load point, including possible overlap and dependency effects.

One later address calculation uses an additional register result multiplied by 2²⁶, while its stored word is that result multiplied by 2²⁴. The source of that additional result is not sufficiently described to substitute a normal scalar return contract.

### Named dependency and stack exposure

The only dependency with a supplied opaque identity, F-de87e5a99b91, is called once in the visible body.

Its three explicit arguments are equal. Under the visible mask-and-shift chain, their common value is eight times a four-bit quantity and is therefore one of 0, 8, 16, …, 120.

The body also passes the address of stack-resident storage to unresolved dependencies on two occasions. Before those calls, the storage has been assigned the third argument. The first call may modify it before the second call observes it.

### Terminal loop

Before entering the terminal loop, the body masks a dependency result to 30 bits and shifts right by 25, producing a value from 0 through 31. It passes twice that value to an unresolved dependency.

The loop then repeats indefinitely in the displayed control flow. Each iteration includes:

- An unresolved call receiving a retained dependency result and a logically right-shifted working value.
- Further unresolved calls.
- A fresh selector-byte read and a zero byte store through selector plus 0x11.
- Further calls receiving transformed dependency results.
- Replacement of the working state using a new dependency result shifted left by 26.

For the first iteration, the right-shifted working value supplied to the initial loop call is zero because the pre-loop value is at most 31. Later iterations do not inherit that bound.

There is no visible break, return, timeout, or error exit. A faulting, non-returning, or control-transferring dependency can prevent subsequent iterations, but that is not a normal exit established by this body.

## Side effects

The visible side effects are immediate memory writes and dependency calls. There is no demonstrated transaction, rollback, or delayed commit.

The write footprint is not bounded to a caller-provided object. It includes low addresses, incoming-state-derived addresses, dependency-result-derived addresses, and locations selected through mutable byte reads.

No explicit allocation or release is established. No ownership transfer can be inferred from storing a word at offset 0x74 or from passing an address to a dependency.

The stack-address exposure supports synchronous dependency access during the call. It does not establish permission to retain or release that address. Whether dependencies retain it is **documented_only**.

No synchronization mechanism is visible. Thread safety, interrupt safety, memory ordering, atomicity, and reentrancy are **documented_only**.

No explicit error reporting is visible. Invalid accesses and call targets are not converted into a status result by the displayed body.

## Dependencies

| Dependency | Established contract at this boundary |
|---|---|
| F-de87e5a99b91 | One visible call with three equal 32-bit arguments, conditionally bounded to multiples of eight from 0 through 120. Return semantics and side effects are unknown. |
| Unresolved indirect dependencies | Numerous ordered calls, including calls whose results supply addresses, stored values, or later arguments. Individual identities and full interfaces are unavailable. |
| Unresolved fixed-target dependency | Receives two explicit zero arguments and a shifted dependency result. Identity, result contract, and side effects are unavailable. |

The unresolved dependencies are not assigned invented function IDs.

No dependency is assumed to preserve globals, selector bytes, pointed-to memory, or exposed stack storage. A call displayed without explicit arguments is not evidence of a genuinely zero-argument interface.

## Acceptance examples

These examples are conditional static acceptance criteria, not runtime observations.

1. **Third-argument aliasing.** Arguments 0x00000001 and 0x00000801 select the same masked word-region base, 0x00010000, and the same wrapping 2²¹-scaled address component. They remain distinct when copied in full into stack storage; whole-function equivalence is not implied.

2. **Zero-condition preservation.** If the tested paired result has low 30 bits equal to zero, the conditional does not replace the retained working value. Bits above that tested range do not make the condition true.

3. **Fresh selector read.** If a selector byte changes from 4 to 9 during intervening calls, successive selector-based stores target 0x15 and 0x1a. Reusing the earlier selector would violate the visible access behavior.

4. **Truncated byte output.** A masked extraction of 1023 stored as a byte contributes 0xff, not a 16-bit or 32-bit value of 1023.

5. **Intermediate write visibility.** The incoming word stored at a sixteenfold-scaled destination precedes its later zero overwrite. A dependency between those writes may observe the nonzero intermediate value.

6. **Retained global sample.** If the global region changes after its sampled low word is first stored, the later repeated store still uses the earlier retained word.

7. **Bounded named call.** F-de87e5a99b91 receives equal arguments divisible by eight and no greater than 120, assuming the visible unsigned transformations execute as represented.

8. **Loop entry versus continuation.** The first loop call’s shifted working argument is zero. If a later dependency result is 1, the subsequent 26-bit left shift followed by an eight-bit logical right shift yields 0x00040000, not zero.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and complete effective inputs.
- Reliability of the recovered control flow beyond the supplied representation.
- Identities and semantics of unresolved dependencies.
- Byte order, alignment behavior, memory mappings, and access permissions.
- Meaning of low-address and overlapping global storage.
- Signed-character behavior and target-specific overflowing signed arithmetic.
- Allocation, release, retention, and ownership policies inside dependencies.
- Exception, trap, nonlocal-transfer, and fault behavior.
- Concurrency guarantees and application-level purpose.

The infinite terminal loop is explicit in the supplied representation. Its validity for the original executable is subject to the representation’s control-flow warnings.

## Evidence

This contract uses only the supplied static representation and dependency mapping. No runtime tests have been performed, and no independent implementation inspection has occurred.

The static evidence supports the displayed argument widths, byte and word access forms, masks, shifts, call ordering, explicit conditional, stack-address exposure, named dependency invocation, and unconditional terminal loop.

It does not establish dependency purity, domain semantics, ownership, memory safety, or a complete executable-level calling contract. Those limitations are retained rather than replaced with inferred behavior.
