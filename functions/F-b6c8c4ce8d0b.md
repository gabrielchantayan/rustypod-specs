<!-- Trusted provenance: F-b6c8c4ce8d0b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b6c8c4ce8d0b

## Purpose

F-b6c8c4ce8d0b performs a globally controlled, state-driven operation involving byte transformations, computed addresses, a one-argument resource-producing dependency, a seven-argument processing dependency, an external three-argument operation, and a release-shaped dependency.

**Established static evidence:** operations are selected by a dispatch loop whose transitions depend on global reads, retained working state, and secondary outputs from dependencies. The supplied representation does not establish an initial dispatch outcome, a successful execution sequence, or termination.

**Inferred intent:** the repeated 1,416-byte address stride and resource-shaped calls suggest processing fixed-size records. Neither a record type nor an allocation, copying, or ownership protocol is established.

This contract specifies operations conditionally on selecting their states. Naming an operation does not assert that its state is reachable under the unavailable global contents and dependency behavior.

## Interface

### Inputs and result

| Position | Width | Established use |
|---|---|---|
| First | Signed 16-bit integer | In state 13, multiplied by 67 and reduced to its low eight bits. |
| Second | 32-bit integer or address representation | In state 13, copied into a working slot subsequently used for nonzero classification and computed addressing. Other states can overwrite that slot. |
| Third | 32-bit integer | In state 13, combined with global multiplication and subtraction coefficients. No semantic unit is established. |
| Fourth | Opaque 32-bit value | In state 13, copied into a retained slot. If state 27 is subsequently selected, that slot is the fourth argument to F-1949a9c9d663. |
| Result | Unsigned 32-bit value | State 4 returns the current result-bearing working value. |

The working slots for the second and fourth inputs initially contain zero; capturing those inputs is a state-13 action, not an unconditional entry action. Consequently, selecting state 27 does not by itself establish that its fourth dependency argument equals the original fourth input.

The result-bearing working value also initially contains zero. Other states can replace it with arithmetic results, predicates, or transformed dependency results. Its interpretation as a pointer, count, Boolean, or error code is unknown.

### Conditional preconditions

For any selected path:

- Global storage and indirect references used on that path must support the indicated reads.
- Computed byte addresses must identify readable bytes.
- The record-field address must support a 32-bit read, including any target alignment requirement.
- The shared-byte target must support its selected read or write.
- Arguments passed to dependencies must satisfy their unavailable contracts.
- Address calculations must produce valid target addresses for normal continuation.

No visible bounds check establishes these conditions. A zero input or dependency result does not, by itself, establish an immediate error return.

## Behavior

### Entry captures and repeated dispatch reads

Entry initializes extensive private working state to zero and captures six global values. In their shown read order, these supply:

1. An initialization-transition seed.
2. A helper-state seed.
3. A resource-classification transition seed.
4. Another helper-state seed.
5. An alternate selector seed.
6. The initial selector.

These are entry-captured values. Their retained copies may later be transformed or replaced; they are distinct from subsequent reads of global storage.

**Every dispatch iteration has an additional established read schedule:**

1. Read the global used as the fallback-transition contribution.
2. Read the dispatch-base global.
3. Subtract that dispatch base from the current selector and select a case.

The fallback-transition global is read even when the selected case does not use its captured value. Both reads occur on an iteration selecting state 4, before the function returns. They must not be omitted merely because the selected state has no other memory operation.

The fallback contribution is captured before the dispatch-base read. If fallback behavior is selected, it uses that iteration’s captured contribution rather than an assumed fresh read after the shared-byte write.

Dispatch indices span 0 through 39. Index 18 and all unmatched indices select fallback behavior. These are state labels, not execution sequence numbers. No iteration bound is visible, and state 4 is the only explicit normal return.

### Arithmetic and retained two-word values

Byte reductions retain the low eight bits and therefore yield values from 0 through 255. In state 13, the first input contributes through multiplication by 67 followed by that reduction. Inputs differing by 256 have the same result at this transformation, not necessarily the same whole-function behavior.

Other operations distinguish:

- Signed 16-bit narrowing.
- A signed eight-bit interpretation used to extract a branch sign.
- Unsigned logical and signed arithmetic right shifts.
- 32-bit arithmetic and predicates.
- An unsigned 64-bit multiplication with separate upper and lower halves.
- Explicit 32-bit carry and borrow contributions.

Width and signedness are part of the contract. Unbounded mathematical arithmetic is not an adequate replacement. The supplied representation does not independently establish source-language signed-overflow guarantees.

For the four-argument dependency calls, a retained pair consists of a low 32-bit word followed by a high 32-bit word. State 35 constructs this pair using a multiplication by 41, upper/lower-half extraction, signed contributions, carries, and a two-bit left shift across the word boundary. It also stores a separate incremented pair:

- The incremented low word is the retained low word plus four, reduced to 32 bits.
- The incremented high word is the retained high word plus one exactly when that low-word addition carries, again reduced to 32 bits.

Both pairs initially contain zero. The incremented pair is retained state, not an expression that is necessarily recomputed when used.

### Four-argument calls and their read boundaries

If **state 0** is selected, F-7071f254f784 receives, in order:

1. The low word of four minus the retained pair.
2. The high word of that subtraction.
3. The retained low word.
4. The retained high word.

The subtraction is a two-word operation. Its low word is four minus the retained low word, modulo \(2^{32}\). Its high word is the negated retained high word minus a borrow of one exactly when the unsigned retained low word exceeds four, modulo \(2^{32}\).

The established state-0 order is:

- Form these arguments from retained state and call F-7071f254f784.
- Read the global coefficients for the following arithmetic contribution.
- Read the shared-byte reference and then the shared byte.
- Read further coefficients used to transform that byte and select subsequent state.

Thus, the arithmetic coefficients and shared byte are observed after the dependency call, not before it.

If **state 21** is selected, the four arguments are:

1. The separately retained incremented low word.
2. The separately retained incremented high word.
3. The retained low word.
4. The retained high word.

The call occurs before the global coefficient reads used to construct the following working values and addresses. Subsequent calculations include a working address formed with a 1,416-byte stride and another address four bytes beyond it.

Neither call consumes an explicit return value. This does not make either call removable: its effects are unknown.

### Shared-byte operations

States 0 and 22 read the byte through a shared global reference. Their initial transformations differ:

- State 0 retains the low byte of 87 times the observed byte plus 252.
- State 22 retains the low byte of 243 times the observed byte plus 174.

Fallback behavior, including state 18, writes the low byte of a retained working value plus 230 to that shared location. It then reads the additional transition globals and calculates another selector; it does not immediately return.

The write follows the two dispatch-prefix reads described above. The fallback-transition contribution used afterward remains the value captured before dispatch.

No synchronization is visible. The two read sites need not observe the same byte, and the shared reference itself must not be assumed immutable.

### Resource-producing call and classification

If state 30 is selected, globally parameterized arithmetic constructs a 32-bit request argument for F-d33f6d597e5d. Its 32-bit result is retained for several roles, including a possible address base and a later argument to F-5e3309c9d083.

The immediate classification is exactly zero versus nonzero:

- Zero produces classification one.
- One produces classification zero.
- Every other unsigned 32-bit result produces classification zero.

There is no special rejection of one. The result does not cause an immediate function return. State 30 continues with helper calls, global reads, private-state updates, and transition selection.

The request’s units, resource semantics, and meaning of a zero result remain unknown.

### Seven-argument processing call

If state 27 is selected, F-1949a9c9d663 receives:

| Position | Argument |
|---|---|
| 1 | The low byte of the current transformed byte value minus 116. |
| 2 | A value read from a particular global location, reduced by 112. |
| 3 | A retained transformed 32-bit working value. |
| 4 | The retained fourth-input slot, initially zero and assigned the original fourth input by state 13. |
| 5 | A retained working base. |
| 6 | A read of the same global location used for argument 2. |
| 7 | A read of that global location reduced by 208. |

“Same global location” does not establish a single cached observation. The representation contains separate references; it does not establish a total order among reads within argument evaluation.

After the call, further global reads transform its 32-bit result. The function then records whether the current second-input-associated working slot is nonzero. That slot may contain the original second input, a later computed address, or its initial zero value, depending on preceding states.

The retained working base is also saved for later resource-shaped use. Numerous calls to F-870c4fcf7295 and interleaved global reads follow. The processing result is not directly returned unchanged.

### Computed reads and external operation

If **state 29** is selected:

- A computed address based on one retained base is used for a byte read.
- That byte undergoes low-byte and subsequent arithmetic transformations.
- A different computed address based on another retained base is used for a second byte read.
- Further transformations combine the observations into arithmetic and a sign-bit-dependent transition.

The first byte read and its intervening transformations precede the second byte read. No dependency call intervenes. The evidence does not establish matching buffers, matching offsets, non-aliasing, equality comparison, or an encoding check.

If **state 36** is selected, the function forms a record address from a retained base and a transformed index multiplied by 1,416, then reads a 32-bit field at byte offset 24. That field is transformed into a state-selection predicate. No complete record layout or valid record count is supplied.

If **state 39** is selected, the function constructs two addresses using the same 1,416-byte stride. The external three-argument dependency receives:

1. The newly calculated address associated with the second-input working lineage.
2. The newly calculated retained-base address.
3. A global value read for the call.

Afterward, further global coefficient reads and arithmetic determine the next transition. No explicit result from this dependency is consumed. Its argument order is established, but destination/source roles, size units, and copying semantics are not.

### Release-shaped call

If state 15 is selected:

1. A global coefficient is read and multiplied by a retained working value.
2. F-5e3309c9d083 is called with the retained resource-shaped value.
3. Additional global coefficients are read and combined with the pre-call arithmetic contribution.
4. The result-bearing working value and selector are updated.

The pre-call coefficient observation and post-call observations are distinct boundaries. Neither moving all reads before the call nor recomputing the pre-call contribution afterward preserves this schedule.

No explicit dependency result is consumed, and no immediate function return follows.

## Side effects

Direct nonlocal operations include global reads, indirect shared-reference reads, shared-byte reads, one-byte fallback writes, two computed byte reads, and a computed 32-bit record-field read.

Dependency effects on globals, addressed memory, allocation state, and external resources are unknown. In particular:

- Entry-captured values remain retained snapshots unless explicitly updated.
- Dispatch-prefix globals are reread each iteration.
- Reads shown after a dependency must remain after it.
- Interleaved helper calls do not authorize caching later global observations.
- Address arithmetic alone does not establish a write to the addressed object.

The representation supplies no established ownership transfer, guaranteed release, rollback, bounds-error report, dedicated null-input error, thread-safety mechanism, or termination guarantee. These absences do not constrain unknown dependency internals.

The relative order of distinct operations described above is established. A total read order within a compound arithmetic expression is not independently established by the supplied representation.

## Dependencies

| Opaque identity | Observed interface | Established limitation |
|---|---|---|
| F-d33f6d597e5d | One 32-bit argument; 32-bit result retained. | Allocation semantics, size units, ownership, and failure convention unknown. |
| F-5e3309c9d083 | One retained 32-bit argument; no explicit result consumed. | Release semantics and accepted argument values unknown. |
| F-7071f254f784 | Four 32-bit arguments at states 0 and 21, with exact pair ordering specified above. | Pair interpretation and effects unknown. |
| F-870c4fcf7295 | Repeated two-argument calls; second argument always 2,147,483,647. | Secondary outputs affect retained state and dispatch; exact ABI and mathematical meaning unknown. |
| F-1949a9c9d663 | Seven arguments; 32-bit result transformed afterward. | Processing, memory access, ownership, and error conventions unknown. |

The external three-argument dependency has no supplied opaque function ID. Its identity and semantics remain **documented_only**; no replacement identity is invented.

F-870c4fcf7295 cannot safely be modeled as an ordinary single-result operation without resolving its secondary-output convention. Its call arguments and the global reads between calls remain significant even where no ordinary return value is consumed.

No dependency is assumed to preserve globals or to acquire, retain, transfer, or release memory.

## Acceptance examples

These are conditional static criteria, not execution results. They do not establish state reachability.

1. **Return still observes dispatch globals.** If the next dispatch selects state 4 with result-bearing value 0x80000005, the fallback-transition global is read first and the dispatch-base global second. The function then returns unsigned 2,147,483,653.

2. **Entry snapshot versus later read.** If a dependency changes the dispatch-base global, the next iteration uses its new observation. That change does not itself replace an entry-captured seed retained in private state.

3. **State-0 subtraction without borrow.** With retained low/high pair \((4, 7)\), F-7071f254f784 receives \((0,\ 0xFFFFFFF9,\ 4,\ 7)\).

4. **State-0 subtraction with borrow.** With retained pair \((5, 0)\), its arguments are \((0xFFFFFFFF,\ 0xFFFFFFFF,\ 5,\ 0)\). Treating the subtraction as low-word-only arithmetic is incorrect.

5. **Increment carry.** If state 35 constructs retained pair \((0xFFFFFFFC, 7)\), its stored incremented pair is \((0, 8)\). If state 21 subsequently uses those unchanged pairs, its arguments are \((0,\ 8,\ 0xFFFFFFFC,\ 7)\).

6. **Retained increment, not recomputation.** If state 21 is selected while both pairs retain their initial zero contents, it supplies four zeros. Replacing its first pair with a freshly computed four would change behavior.

7. **Post-call shared observation.** If the state-0 dependency changes the shared byte or its reference, the subsequent shared-byte operation observes the post-call storage. An entry-time byte snapshot is not equivalent.

8. **First-input reduction.** In state 13, first-input values 1 and 257 both contribute byte value 67. This does not establish identical later execution.

9. **Shared-byte wraparound.** Fallback behavior with write-source value 40 writes byte 14, because 270 reduces modulo 256.

10. **Resource classification.** A resource-producing result of zero classifies as one. Results one and 0xFFFFFFFF classify as zero. None alone requires an immediate return.

11. **Field address and read order.** A state-36 record address of 0x1000 requires a 32-bit read at 0x1018. In state 29, reversing the two explicit byte observations violates their established order where read order is observable.

12. **Release boundary.** If the release-shaped dependency changes a post-call coefficient, subsequent arithmetic uses that later observation while retaining the contribution calculated before the call.

## Uncertainties

The following remain **documented_only**:

- Actual global contents, initial selected state, and reachable transition graph.
- Successful-path ordering, iteration count, and termination.
- Semantic input ranges beyond the established widths.
- Exact signed-overflow and target address-arithmetic guarantees.
- Dependency bodies, ABI details, and secondary-output semantics.
- Interpretation of the two-word arguments beyond their construction and ordering.
- Allocation sizes, alignment, ownership, and cleanup obligations.
- External-operation semantics and third-argument units.
- Complete record layout, valid counts, and aliasing constraints.
- Result meaning and error encoding.
- Behavior after invalid memory accesses or unmet dependency preconditions.
- Concurrency, reentrancy, and a total ordering of reads within compound expressions.

These unknowns do not erase the established entry captures, per-iteration read schedule, argument construction, or call/read boundaries.

## Evidence

This contract rests solely on static inspection of the supplied function representation and dependency identity map.

Established evidence includes input and result widths; zero-initialized working slots; conditional input capture; ordered entry global captures; the two mandatory dispatch-prefix reads; explicit call boundaries; two-word carry and borrow behavior; byte reductions; argument positions; shared-byte accesses; computed read widths; the 1,416-byte stride; the 24-byte field offset; zero/nonzero classification; and the explicit return state.

Record processing, allocation, transfer, and release are inferred roles, not established dependency semantics. Global contents, dependency implementations, target ABI documentation, and execution traces were not supplied.

No runtime tests have been performed.
