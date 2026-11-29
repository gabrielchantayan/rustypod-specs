<!-- Trusted provenance: F-6c2a60ff6df7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-6c2a60ff6df7

## Purpose

F-6c2a60ff6df7 accepts six 32-bit inputs and conditionally processes bytes using a private 256-byte workspace, caller-associated memory, externally supplied address values, and two dependencies. Its result is a 32-bit value assembled through externally controlled arithmetic and state transitions.

**Established static evidence:** the representation specifies memory accesses, byte transformations, dependency calls, and conditional result updates. Missing external-word values and dependency contracts prevent a complete mapping from public inputs to execution paths or results.

**Inferred intent:** the byte operations resemble accumulation or comparison after data acquisition. No named checksum, validation, authentication, decoding, or comparison algorithm is established.

This contract describes conditional behavior of represented paths. It does not establish that every path is reachable, that setup precedes use, or that execution terminates.

## Interface

### Inputs and return value

The interface has six 32-bit argument slots and a signed 32-bit return representation.

| Input | Established use after the argument-setup path |
|---|---|
| Argument 1 | Multiplied by an external word; that product is multiplied by another external word to form an internal selector or limit. |
| Argument 2 | Retained as a possible external byte-source address. |
| Argument 3 | Tested for zero and retained for the third argument to F-9f7566907d31. |
| Argument 4 | Multiplied by an external word to establish a working value. |
| Argument 5 | Tested for zero and retained for the seventh argument to F-9f7566907d31. |
| Argument 6 | Tested for zero and retained as the base of a structured memory region. |

Arguments 1–4 are saved during entry initialization. Their operational working forms, and the retained forms of arguments 5–6, are established by a separate state. Before that state executes, several relevant working values remain zero.

The return bit pattern is established only conditionally. No interpretation as success, failure, length, or comparison ordering is supplied.

### Address conversions and memory layout

The representation explicitly converts computed 32-bit addresses to pointers for structured-word and external-byte accesses. In particular, the address derived from argument 6 plus `0x1E0` is retained as a pointer to a signed 32-bit integer.

These conversions do **not** establish address validity, alignment, pointer representation, permission checks, or access-failure recovery.

The structured-memory paths use the following partial layout:

| Offset from retained argument-6 base | Established use |
|---|---|
| `0x1DC` | Address converted to a pointer and dereferenced for a 32-bit word. |
| `0x1E0` | Address converted to and retained as a 32-bit-integer pointer; dereferenced on several paths and potentially passed to F-9f7566907d31. |
| `0x2E4` | Address formed as a working value; potentially copied into the fifth argument supplied to F-9f7566907d31. |

The two word locations require four readable bytes whenever their accesses execute. The dependency may require additional permissions or extents, which are unknown. Forming the `0x2E4` address does not establish an access size.

Other paths convert computed addresses to byte pointers and read one unsigned byte at a time. Their bases can derive from argument 2 or external address-valued words. No accessible length is established.

### Private storage and lifetime

The invocation contains:

- A 256-byte workspace, without explicit initialization.
- A four-byte cell initialized to zero.
- A result slot initialized to zero.
- Numerous 32-bit working values, many initially zero.
- A retained structured-word pointer initially null.

F-9f7566907d31 receives addresses of the workspace and four-byte cell. Their lifetime ends with the invocation. Dependency ownership and retention rules are unknown; the routine does not establish that retained addresses remain usable afterward.

The body does not subsequently read the four-byte cell. Its initialization and exposure to the dependency are established, but its meaning is not.

## Behavior

### Entry initialization

Before dispatch, the routine saves arguments 1–4 and initializes private storage. Its initialization reads external words in this order:

`0x0835FDD0`, `0x0835FDC8`, `0x0835FDD4`, `0x0835FDD8`, `0x0835FDCC`, `0x0835FDDC`.

The last supplies the initial dispatch state. Other loaded values seed working control state. Their values are unavailable.

### Dispatch: separate guard and switch evaluations

Every return to the dispatch point begins with a range guard. The guard reads the external 32-bit word at `0x0835FDE0` and adds it to the current state using unsigned 32-bit arithmetic.

If that sum exceeds 29, execution takes the out-of-range result-setting path. It does not perform the four preparatory reads listed below for that dispatch attempt.

If the guard sum is at most 29, the routine performs these external reads in order:

| Order | External word | Represented operation |
|---|---|---|
| 1 | `0x0835FE4C` | Interpret as signed 32-bit and right-shift by 28. |
| 2 | `0x0835FE70` | Interpret as signed 32-bit and right-shift by 1. |
| 3 | `0x0835FE50` | Interpret as signed 32-bit and right-shift by 28. |
| 4 | `0x0835FE78` | Interpret as signed 32-bit and right-shift by 1. |

Only afterward does the switch read `0x0835FDE0` **again**, adding that independently obtained word to the current state to select a case.

The guard sum and switch selector are therefore distinct evaluations. Without a stable-memory precondition, their values need not agree. The four intervening reads are part of the represented access sequence even when the switch selects the immediate-return case.

Switch selectors 0–29 have represented cases. If the guard passes but the second selector lies outside that range, no listed case is selected. The representation then reaches the shared F-870c4fcf7295 tail rather than the guard’s out-of-range result-setting path. That tail uses existing working operands; one lacks a guaranteed prior assignment on all such executions. A defined result or recovery behavior for this situation is **documented_only**.

### State progression and predicates

State transitions depend on external words, XOR updates, sign-derived conditions, zero predicates, and secondary outputs from F-870c4fcf7295. Several paths perform multiple dependency calls before selecting the next state. An output captured from an earlier call may remain relevant after later calls.

One argument-setup state establishes workspace indices 0 and 1, the operational forms of the public arguments, and the selector derived from argument 1. Separate states test the retained forms of arguments 3, 5, and 6 for zero.

Those predicates are not established public validation rules. The supplied information does not prove that a zero argument 6 is rejected before a structured access, or that a zero argument 2 cannot reach an external-byte read.

External words used after dependency calls must remain fresh reads. Neither dependency is known to preserve global storage.

### Structured-memory accesses

The structured setup path forms addresses at offsets `0x1E0` and `0x2E4`. It reads the word at `0x1E0` twice, in separate arithmetic expressions, before its subsequent dependency calls.

These are two represented dereferences, not one established snapshot. No synchronization guarantees equality of their values.

Another path reads the word at `0x1DC`. A further path dereferences the retained `0x1E0` pointer again and copies the working `0x2E4` address into the slot later used as the fifth acquisition argument.

The read values affect multiplication, bitwise expressions, and sign-derived state choices. Descriptions of these fields as lengths, capacities, flags, or counts remain **documented_only**.

### Acquisition call

A reached acquisition path invokes F-9f7566907d31 with eight arguments in this order:

1. A current 32-bit working value.
2. Literal zero.
3. The retained argument-3 working value.
4. The retained structured-word pointer, potentially the argument-6 base plus `0x1E0`.
5. A retained working address, potentially the argument-6 base plus `0x2E4`.
6. The private workspace address.
7. The retained argument-5 working value.
8. The private four-byte-cell address.

The fourth and fifth slots initially contain null and zero respectively. Forming the structured addresses does not alone establish that every slot required by the call has already been populated. The unresolved transition graph prevents an unconditional setup-before-call guarantee.

The primary return from F-9f7566907d31 feeds arithmetic and a sign-bit predicate. Several F-870c4fcf7295 calls follow before the corresponding state choice completes.

A negative or nonzero acquisition result is not established as an immediate return or failure status. The dependency is not known to fill the workspace completely, preserve its other arguments’ memory, or preserve external words.

### Internal selector values 16 and 20

One state clears two working values, performs control-state updates and dependency calls, and then examines the internal selector derived from argument 1:

- Selector 16 loads one pair of external words and transitions elsewhere.
- Selector 20 loads a different pair and takes another transition.
- Every other value proceeds directly into the acquisition path after the preceding updates.

One of the selected values can serve as an external-byte source base. These external words therefore cannot all be treated as ordinary scalar parameters.

The selector comparisons are distinct from dispatch case numbers. Missing multipliers prevent identifying which public argument-1 values produce either selector.

### Byte processing

All direct workspace accesses are one byte wide. Index expressions include initialized values 0 and 1, evolving working indices, and products involving external words. No general check against the workspace size of 256 is established.

Workspace bytes are unsigned. Several paths multiply a byte by 159 and retain the low eight bits. The intermediate conversion through unsigned 16-bit and signed 16-bit representations does not sign-extend the original byte: values 0–255 are representable in signed 16 bits.

Another path transforms an external unsigned byte by multiplying by 99, adding 188, and retaining the low eight bits.

The relevant access patterns include:

- A paired-workspace path reads one indexed byte and then another, initially associated with indices 0 and 1. Its subsequent control-state dependency calls follow these reads and their arithmetic.
- One mixed-source path reads a workspace byte, then reads an external byte twice at the same computed address through separate expressions. No dependency call occurs between those external reads.
- Another mixed-source path reads a workspace byte, then one external byte, before accumulator and index updates.
- Additional paths read a single workspace byte at an evolving or externally scaled index.

Repeated external reads must not be replaced by a cached value without an additional stable-memory precondition.

The resulting values enter 32-bit multiplication, addition, subtraction, complements, OR, XOR, and sign-based predicates. The unknown external words prevent reducing those expressions to a named algorithm.

The routine directly reads but does not directly populate the workspace. Defined byte processing therefore requires that the bytes actually read have previously acquired defined values, potentially through F-9f7566907d31. Complete initialization is not established.

### Result and termination

Both the guard’s out-of-range path and one explicitly selected case reach a result-setting path. That path multiplies a freshly read external word by a current working value, stores the product in the result slot, and invokes F-870c4fcf7295 to continue execution.

A separate terminal case returns the current result slot. It still requires the dispatch guard, four preparatory reads, and independent switch-selector read described above.

Consequently, reaching the terminal case with the initial result returns zero. Reaching it after replacement returns the current product’s bit pattern. Setting the result does not itself terminate execution.

No iteration bound or eventual-return guarantee is established.

### Arithmetic constraints

The represented integer widths are 32 bits except for explicit byte and 16-bit conversions. Unsigned arithmetic wraps modulo \(2^{32}\). Byte truncation retains the low eight bits; it does not saturate.

Unsigned right shift by 31 yields a bit value of 0 or 1. Signed right shifts must be distinguished from logical shifts, including the four dispatch-preparation shifts. Replacing their signed interpretation with unsigned shifting changes negative-word behavior.

The representation alone does not resolve portable signed-overflow semantics, overflowing address additions, or all target-specific signed-shift details. A bit-exact reproduction requires an established execution model rather than unbounded arithmetic.

## Side effects

Directly represented effects are:

- Ordered external-word reads during initialization, dispatch, and state processing.
- Conditional structured-word and external-byte reads.
- Reads from private workspace bytes.
- Writes to private working storage.
- Calls to both dependencies.
- Exposure of private and potentially caller-associated addresses to F-9f7566907d31.

No direct store through a public argument appears. This does not establish caller-memory preservation: the acquisition dependency receives addresses that can designate caller-associated storage.

No direct allocation, release, explicit cleanup, exception recovery, retry policy, or access-failure handler appears. Invalid accesses are not shown being converted into a documented result.

Dependency effects remain unknown, including allocation, release, I/O, logging, global mutation, and writes through supplied addresses. Reentrancy, thread safety, rollback, and ownership preservation are not established.

The specified read sequence is evidence from the supplied representation, not a verified hardware transaction trace or a guarantee that ordinary memory is volatile.

## Dependencies

| Opaque ID | Established interaction | Unresolved contract |
|---|---|---|
| F-870c4fcf7295 | Repeated two-argument calls with a computed first operand and second operand `0x7FFFFFFF`. Secondary outputs update working values or dispatch state. | Output meaning, secondary-output calling convention and definedness, valid inputs, global effects, ownership effects, and termination. |
| F-9f7566907d31 | Eight-argument acquisition call with workspace and four-byte-cell addresses, plus state-dependent values and addresses. Primary return affects arithmetic and control flow. | Write extents, cell meaning, required permissions, retention, ownership or release behavior, errors, global effects, and termination. |

Treating F-870c4fcf7295 as a conventional single-result dependency would omit behavior. Its fixed second argument does not establish division, remainder, range reduction, or random-number generation.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Immediate-return dispatch.** If the guard passes and the independent switch selector is 15, the routine performs the ordered reads at `0x0835FE4C`, `0x0835FE70`, `0x0835FE50`, and `0x0835FE78` before the second `0x0835FDE0` read and return. A description that bypasses those reads is incomplete.

2. **Changing selector word.** If the guard sum is 15 but the later switch sum is 27, the selected behavior is the result-setting case, not the terminal case. This example assumes the external selector word can change between reads.

3. **Guard rejection.** If the guard sum is 30, execution takes the out-of-range result-setting path without the four preparatory reads. That path still reads `0x0835FE4C` for its own multiplication.

4. **Guard passes, switch misses.** If the guard sum is 29 and the later switch sum is 30, execution does not retroactively take the guard-rejection path. It reaches the shared dependency-call tail; defined operands are not guaranteed.

5. **Byte truncation.** A reached multiply-by-159 transform maps workspace bytes 0, 1, and 255 to 0, 159, and 97 respectively. These values do not determine the final return.

6. **External-byte transformation.** The multiply-by-99/add-188 path maps external byte 0 to 188 and byte 1 to 31 after eight-bit truncation.

7. **Repeated structured read.** If the structured setup path executes, the `0x1E0` word is read twice. Both accesses require validity; equality requires an additional stability assumption.

8. **Workspace boundary.** If an executed workspace read uses index 256, it is outside the represented workspace. No clamping, wrap-to-zero indexing, or checked error is established.

9. **Negative acquisition result.** A negative F-9f7566907d31 return participates in arithmetic and state selection; immediate failure return is not established.

10. **Initial result.** If the terminal case is selected while the result slot remains unchanged, the return is zero. Zero is not thereby a success status.

## Uncertainties

The following remain **documented_only**:

- External-word values, stability, aliasing, and overlapping storage.
- Initial reachable state graph, setup ordering, iteration count, and termination.
- Defined shared-tail operands when the independent switch selector misses all cases.
- Public input domains, readable extents, writable dependency extents, and permitted overlap.
- Pointer representation, alignment behavior, endianness, and access-failure behavior.
- Signed-overflow and target-specific shift semantics.
- Whether all accessed workspace bytes are initialized.
- Dependency output, ownership, retention, release, and global-effect contracts.
- Exact arithmetic reductions and final result meaning.

These gaps do not justify inventing validation, stable globals, complete workspace initialization, or cleanup guarantees.

## Evidence

**Established static evidence:** six 32-bit inputs; a signed 32-bit return representation; a private 256-byte workspace; a zero-initialized four-byte cell and result slot; 30 switch cases; separately evaluated guard and switch selectors; four ordered intervening signed-shift reads; explicit computed-address-to-pointer conversions; conditional memory accesses; two opaque dependencies; and a distinct terminal case.

**Inferred intent:** acquisition followed by byte accumulation or comparison. No named algorithm is established.

**Unavailable evidence:** external-word definitions, dependency implementations, caller contracts, verified target calling conventions, and instruction-level confirmation of arithmetic and physical memory accesses.

No runtime tests have been performed. Acceptance examples describe consequences of the static representation under their stated conditions, not observed execution.
