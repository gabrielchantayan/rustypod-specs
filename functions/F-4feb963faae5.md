<!-- Trusted provenance: F-4feb963faae5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4feb963faae5

## Purpose

F-4feb963faae5 accepts two 32-bit arguments and performs globally controlled dispatch over object-field inspection, dependency calls, arithmetic, field updates, and cleanup-like operations. If execution reaches its return operation, it returns an unsigned 32-bit word.

**Established static behavior:** the supplied representation establishes individual operations, their immediate ordering, dependency arguments, and several persistent internal state changes. Missing global contents prevent determining a complete path or an argument-to-result mapping.

**Inferred intent:** the function appears to select processing modes, obtain a temporary value and associated size, populate object-associated fields, and perform selected cleanup. Resource meanings and public mode encodings are not established.

**Documented-only unknowns:** reachability, termination, success conventions, ownership, dependency effects, and required global initialization remain unresolved.

No runtime tests have been performed. Acceptance examples below are conditional static obligations, not observations of executed paths.

## Interface

### Arguments and result

| Position | Width | Established use |
|---|---:|---|
| First argument | Signed 32 bits | Retained; multiplied by the first entry-captured multiplier when the base-establishing operation executes. |
| Second argument | Signed 32 bits | Retained as an address-like word; installed as the active object base only by the base-establishing operation. |
| Result | Unsigned 32 bits | Returned from an initially zero result slot, which a separate operation can replace. |

No argument validation, public enumeration, valid range, or result-code interpretation is established.

The **active object base initially equals zero**, not the second argument. Before base establishment, object-relative operations therefore address low memory: field `0x60` refers to address `0x00000060`, and the embedded-region address is `0x00000028`. A valid second argument alone does not establish safe execution.

### Addressed layout

All offsets are relative to the current active base.

| Offset | Access width or use | Established use |
|---|---|---|
| `0x28` | Address | Embedded-region argument; extent unknown. |
| `0x60` | 32 bits | Tested, read for a dependency, exposed as an output address, explicitly cleared. |
| `0x64` | 32 bits | Tested, read for a dependency, exposed as an output address, explicitly cleared. |
| `0x68` | 32 bits | Tested, read for a dependency, exposed as an output address, explicitly cleared. |
| `0x6c` | 32 bits | Tested, read for a dependency, exposed as an output address, explicitly cleared. |
| `0x70` | 32 bits | Tested, read for a dependency, exposed as an output address, explicitly cleared. |
| `0x8c` | 8 bits | Written with zero. |
| `0x8d` | 8 bits | Written with two. |
| `0xa0` | 32 bits | Tested; supplied to acquisition and query dependencies. |
| `0xa4` | 32 bits | Tested; supplied to acquisition, query, and cleanup-like dependencies. |
| `0xa8` | 32 bits | Tested; supplied to acquisition, query, and cleanup-like dependencies. |
| `0xac` | 32 bits | Tested; supplied to acquisition, query, and cleanup-like dependencies. |
| `0xb0` | 32 bits | Tested; supplied to acquisition, query, and cleanup-like dependencies. |

The largest explicit field access extends through offset `0xb3`. This is not an established allocation size; dependencies may require more memory.

Three initially zero local slots are exposed by address: a 32-bit temporary-value slot, a signed 32-bit size-like slot, and a 32-bit auxiliary-output slot. “Size-like” describes usage, not established units or validity constraints.

## Behavior

### Entry captures and live reads

Entry captures the first multiplier, then the second multiplier. It next initializes output slots, result storage, and several arithmetic words to zero, and subsequently captures the initial dispatch state. The active base and remaining carried words are initialized before the first dispatch.

Both multipliers remain captured values. Later changes to their originating globals do not change these copies. The initial dispatch-state global is not automatically reloaded on subsequent iterations.

The dispatch-offset global, by contrast, is referenced on **every dispatch evaluation**. Other arithmetic factors, dependency argument globals, transition globals, and direct replacement values are live reads at their respective operations.

Repeated references to one global are not established to agree. This applies both across dependency calls and within operations that reference the same global more than once. The access order described here is the static representation’s order, not a synchronization guarantee.

### Dispatch and internal state

Dispatch combines the current state with the live dispatch offset. Operations either replace the state directly or derive it arithmetically from two transition values and a condition. Operation listing order does not establish execution order or reachability.

The following descriptive terms distinguish persistent internal words; they are not public interface fields:

- **Selector storage:** the word used by masked selector operations.
- **Test carry:** a word directly replaced during the `0xa0` and `0xb0` tests.
- **Shared query carry:** a different word directly replaced during the `0xa4` and `0xa8` tests and also used by query and scaling operations.
- **Acquisition carry:** a further word holding several dependency-derived intermediates and directly replaced by the byte-update operation.
- **Working word:** an arithmetic word that can also be directly replaced from a separate global.

These words are distinct. Updating one does not implicitly update the others.

The base-establishing operation first reads its transition global, then installs the retained second argument as the active base, then forms a carried value from the first argument and the first captured multiplier.

The selector-initialization operation, selected by dispatch value `0x6d`, **writes zero to the temporary-value slot before deriving the selector**. It then multiplies the carried input by a live factor, subtracts one, and stores the resulting selector. Its first masked calculation follows.

This reset occurs on every execution of that operation, not just at entry. It has no accompanying dependency call and does not establish release of the displaced temporary. Unless subsequently changed, later consumers receive zero rather than a previously acquired value.

Masked operations use `0xfffffffe`, `0xfffffffd`, `0xfffffffb`, `0xfffffff7`, and `0xffffffef`. Each inclusive-or mask sets every bit except one before further multiplication, subtraction, and bit-31 extraction. These are not established direct tests of five public argument flags.

The **default operation is also selected by dispatch value 10**. It computes a size-based arithmetic condition, reads transition values, and **copies the current acquisition carry into selector storage**. Consequently, later masked operations can use this replacement rather than the selector derived by selector initialization. The default does not explicitly reject invalid input.

### Direct global-to-carry replacements

Several field-test operations change carried state regardless of whether the tested field is zero. Their ordering is established:

| Reached operation | Ordered effects |
|---|---|
| Nonzero test at `0xa0` | Read and test the field; read the alternate-transition global; read the base-transition global; replace the test carry from a live global; perform condition-based state arithmetic. |
| Nonzero test at `0xb0` | Same ordering as `0xa0`, replacing the same test carry from the same global source. |
| Nonzero test at `0xa4` | Read and test the field; read the alternate-transition global; replace the shared query carry from that same replacement source; read the base-transition global; perform state arithmetic. |
| Nonzero test at `0xa8` | Write `198` to the auxiliary-output slot; read and test the field; read the alternate-transition global; replace the shared query carry; read the base-transition global; perform state arithmetic. |
| Byte-update operation | Write zero at `0x8c`; write two at `0x8d`; read and test `0xac`; read the alternate-transition global; read the base-transition global; replace the acquisition carry from the shared replacement source; perform state arithmetic. |
| Dispatch value `0x46` | Read its transition global; replace the working word from a **different** live global; resume dispatch. |

For the first five rows, the replacement source is shared, but it is read anew at each operation. These are direct assignments, not multiplications or dependency arguments. Unknown global contents leave the assigned values unknown, not the assignments themselves.

### Acquisition and queries

F-bde2e4d6e759 receives, in order, the current field value from `0xa0`, `0xa4`, `0xa8`, or `0xb0`, the temporary-value output address, and the size-like output address.

The field is read before invocation. On normal return, arithmetic uses captured multipliers and a live factor read **after** the call; transition globals are also read afterward. The exact scaling and carried-word updates differ by site.

F-85722d246d84 receives, in order:

1. Size-like output address.
2. Current value at `0xac`.
3. Embedded-region address at `0x28`.
4. Temporary-value output address.

Its return is transformed after normal return using captured multipliers and live-factor arithmetic, followed by transition reads.

F-68fd2ef389f6 receives one field value from `0xa0`, `0xa4`, `0xa8`, `0xac`, or `0xb0`. Its returned value is multiplied by the first captured multiplier twice and the second once. The transition global is read afterward. Neither captured multiplier is reloaded.

These calls do not establish that the temporary is nonzero, that the size is positive, or that their combination describes accessible memory.

### Object-processing calls

Arguments below are listed in invocation order. “Region” means the active-base-relative address `0x28`; output addresses likewise use the active base.

| Dependency | Arguments | Established continuation |
|---|---|---|
| F-6c4b8933dc09 | Scaled size; temporary; region; output address at `0x70` or `0x60`; literal `31` | Size uses both captured multipliers before invocation. The `0x70` site transforms the return using a post-call live factor. The `0x60` site ignores the return and then calls F-5e3309c9d083 with the temporary. |
| F-56a504f36ead | Global argument; region; output address at `0x6c`; scaled size; temporary | Size uses the first captured multiplier before invocation. Return-condition arithmetic uses a live factor afterward. |
| F-2e9171c43c11 | Output address at `0x68`; global argument; temporary; region; transformed size; auxiliary-output address | Size transformation precedes invocation. Separate live factors scale and offset the returned value afterward; another live factor participates in its condition. |
| F-e0b79da8cafe | Temporary; global argument; region; output address at `0x64`; transformed size | Size transformation precedes invocation. Return scaling, offset, and condition-factor reads follow normal return. |
| F-224b106ddacc | Output address at `0x68`; global argument; global argument; zero; region; global argument | Return is multiplied by the first captured multiplier twice and the second once. |
| F-0c534032a9a4 | Region; output address at `0x60`; global argument; global argument | No return value is used. |
| F-b04bcea04046 | Region; global argument; zero; output address at `0x64` | A distinct live multiplier is read after return and combined with the returned value and captured multipliers. |

Each listed continuation reads its transition globals after normal return. Argument globals and separately computed size transformations are obtained before invocation. No ordering is established among otherwise unordered argument reads within one invocation expression.

An output address permits a dependency to write. It does not establish initialization, replacement, preservation on failure, or transactional behavior.

### Conditions and arithmetic

Ordinary field tests read a 32-bit word and test whether it is nonzero.

Special conditions at `0x60`, `0x64`, and `0x68` instead make **two separate reads**. The first word is narrowed to an eight-bit character and subtracted from character value one. The second is tested as an unsigned 32-bit word; if greater than one, it replaces the character result with zero.

If both reads agree, zero produces one and every nonzero value produces zero. If the reads disagree, the character can be non-Boolean. Subsequent state arithmetic uses that character numerically and uses exclusive-or with one; it does not normalize an arbitrary character into a Boolean.

Unsigned 32-bit arithmetic retains the low 32 bits. Explicit unsigned bit-31 extraction produces zero or one. Character signedness, signed-looking overflow, and signed-shift interpretation remain documented_only where the representation does not establish portable behavior. In particular, the entire function must not be treated as uniformly unsigned arithmetic.

Constants `42,111`, `42,112`, and `42,171` occur in additions and subtractions around high-bit conditions. They are not established error codes or bounds. Transformed size arguments have no visible saturation or explicit overflow protection.

### Completion and errors

The result-assignment operation multiplies the working word by the second captured multiplier and stores the 32-bit result. A distinct operation returns the current result slot.

Return without prior assignment yields zero. Repeated assignments replace the earlier result.

No explicit diagnostics, rollback protocol, universal cleanup, or termination guarantee is established. Dependency return values affect arithmetic and dispatch, but their success and failure meanings are unknown.

## Side effects

### Explicit field clearing

Cleanup-and-clear operations use this sequence: read the field, invoke the indicated dependency with that value, write zero to the field after normal return, then read the transition global.

| Field | Dependency |
|---|---|
| `0x60` | F-1c7acd1b0122 |
| `0x64` | F-7edad8af3735 |
| `0x68` | F-a8db34e89b44 |
| `0x6c` | F-61ca0dee2b44 |
| `0x70` | F-1c7acd1b0122 |

A replacement written by the dependency is overwritten by the caller’s clear. If the dependency does not return normally, the following clear is not established to occur. Separate test operations do not prove that every cleanup call is guarded.

### Other effects and ownership

F-6218fd808172 receives a value from `0xa4`, `0xa8`, or `0xb0`. F-f23d116c0730 receives three literal zeros followed by the value from `0xac`. Neither pattern immediately clears the source field; transition reads follow normal return.

F-5e3309c9d083 receives the current temporary at several sites. Those calls do not explicitly reset its slot. This differs from selector initialization, which explicitly resets the slot without calling a dependency.

No cleanup-like dependency is established to free memory, close resources, transfer ownership, decrement references, or accept zero.

The body contains no explicit global store. Dependencies may nevertheless modify globals, output slots, or other accessible memory. Local output addresses have function-local lifetimes; safe retention after return is not established.

The byte writes, auxiliary assignment, temporary reset, selector replacement, and carried-word replacements described above are additional explicit state changes. No synchronization, reentrancy, rollback, or lifetime guarantee follows from them.

## Dependencies

Only the observed roles are established:

| Opaque ID | Observed role |
|---|---|
| F-bde2e4d6e759 | Field-based acquisition with two local output addresses. |
| F-85722d246d84 | Acquisition involving `0xac`, the embedded region, and two local outputs. |
| F-68fd2ef389f6 | Single-field query supplying arithmetic input. |
| F-6c4b8933dc09 | Processing into `0x60` or `0x70`. |
| F-56a504f36ead | Processing into `0x6c`. |
| F-2e9171c43c11 | Processing into `0x68`, with auxiliary output. |
| F-e0b79da8cafe | Processing into `0x64`, with transformed size. |
| F-224b106ddacc | Processing into `0x68`, with global arguments. |
| F-0c534032a9a4 | Processing into `0x60`, with global arguments. |
| F-b04bcea04046 | Processing into `0x64`, returning arithmetic input. |
| F-1c7acd1b0122 | Receives `0x60` or `0x70` before explicit clearing. |
| F-7edad8af3735 | Receives `0x64` before explicit clearing. |
| F-a8db34e89b44 | Receives `0x68` before explicit clearing. |
| F-61ca0dee2b44 | Receives `0x6c` before explicit clearing. |
| F-6218fd808172 | Receives `0xa4`, `0xa8`, or `0xb0` without immediate clearing. |
| F-f23d116c0730 | Receives three zeros and `0xac`. |
| F-5e3309c9d083 | Receives the temporary; no result is used. |

No direct recursive call appears. Indirect recursion, global preservation, exceptions, nonreturn, ownership, and retained-address behavior remain unknown.

## Acceptance examples

These examples require that the named operation be reached and that its accesses and calls complete as specified.

1. **Unestablished base.** A `0x60` access before base establishment uses `0x00000060`, regardless of the second argument.

2. **Temporary reset on re-entry.** If the temporary contains a previously acquired value when selector initialization executes again, that operation replaces it with zero without a cleanup call. A subsequent consumer receives zero if no intervening effect changes the slot.

3. **Replacement selector.** If selector storage contains one word and acquisition carry contains a different word, reaching dispatch value 10 replaces selector storage with the latter. Later masked operations use that replacement unless another operation changes it.

4. **Field-test carry update.** Whether `0xa0` is zero or nonzero, reaching its test replaces the test carry from a live global after both transition reads. The field condition does not guard that replacement.

5. **Different replacement ordering.** The `0xa4` test replaces shared query carry between its alternate and base transition reads. The `0xa8` operation additionally writes `198` before reading its field.

6. **Ordered byte and carry effects.** The byte-update operation writes `0x8c`, writes `0x8d`, reads `0xac`, reads both transition values, then replaces acquisition carry.

7. **Separate global replacement.** Dispatch value `0x46` reads its transition first, then replaces the working word from the separate replacement global.

8. **Captured versus live values.** A dependency changing multiplier globals does not change captured multipliers. Changes to a live post-call factor or dispatch offset can affect subsequent arithmetic or dispatch.

9. **Clear after callback.** If the `0x68` cleanup dependency writes a replacement into that field and returns normally, the caller overwrites it with zero before reading its transition.

10. **Two-read condition.** Stable reads of zero produce character one; stable reads of any nonzero word produce zero. First read `255` followed by second read `1` produces character pattern `2`, so subsequent state arithmetic need not select either nominal alternative.

11. **Initial result.** Reaching return without result assignment returns unsigned zero; this establishes no particular argument pair that reaches that path.

## Uncertainties

The following remain **documented_only**:

- Global contents, reachable operation sequences, public modes, and termination.
- Whether intended paths establish the object base before memory access.
- Address validity, alignment, byte order, aliasing, and dependency-required extents.
- Concurrency rules and coherence of repeated field or global reads.
- Dependency success conventions, indirect effects, exceptional exits, and nonreturn.
- Ownership, zero tolerance, safe output-address retention, and temporary lifetime.
- Cleanup coverage, leak freedom, repeatability, idempotence, and rollback.
- Size units, accepted transformed ranges, and unresolved signed arithmetic semantics.

These unknowns do not obscure the explicit temporary reset, selector replacement, direct carry assignments, or their stated ordering.

## Evidence

The supplied static representation establishes argument and result widths, entry captures, zero initialization, object-relative accesses, dependency argument shapes, arithmetic forms, and immediate operation ordering.

The temporary reset precedes selector derivation in dispatch `0x6d`. The shared default/10 operation copies acquisition carry into selector storage. The field tests and byte-update operation contain explicit live global-to-carry assignments, while dispatch `0x46` uses a distinct replacement source after its transition read.

The dependency mapping establishes opaque identities only, not dependency contracts. Global contents and dependency implementations were not supplied. No implementation access, runtime execution, or tests were used.
