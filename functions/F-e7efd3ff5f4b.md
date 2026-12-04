<!-- Trusted provenance: F-e7efd3ff5f4b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-e7efd3ff5f4b

## Purpose

F-e7efd3ff5f4b performs an externally state-dependent sequence of indirect calls and memory accesses, ending in unconditional repetition. No application-level purpose is established.

Repeated clearing and small control-value writes suggest initialization or control-state manipulation. That is **inferred intent**, not a guarantee of reset, initialization, notification, or device-management semantics.

The established behavioral characteristics are:

- Four explicit inputs are supplemented by hidden entry state, shared-memory observations, and additional call-result state.
- Byte, 16-bit, and 32-bit accesses occur in a represented order.
- Numerical address scaling is significant; destinations are not generally adjacent elements of an input buffer.
- Named globals are observed separately at meaningful points. Their values cannot be treated as invariant across calls or potentially aliasing writes.
- Some represented writes target numerical address zero.
- If the repeating tail is reached and all operations continue completing, execution does not return normally.

This contract describes static evidence. It does not establish that every represented operation accurately reflects executable behavior.

## Interface

### Explicit inputs

| Input | Represented width or form | Established use |
|---|---|---|
| First value | 32 bits, uninterpreted | No explicit body use is visible. |
| Second value | 32 bits, uninterpreted | No explicit body use is visible. |
| Address input | Pointer to 16-bit storage | Used as a destination and as a numerical operand in address transformations. |
| Halfword input | 16 bits, uninterpreted | Supplies early 16-bit stores. |

Absence of explicit use of the first two values does not establish independence from them under the unresolved calling convention.

The address input is not established to identify an array, bounded buffer, or structure. Its numerical value participates in multiplication and shifting, including destination scaling by 2, 64, and 128. Those transformations must not be replaced with ordinary element indexing.

### Implicit inputs

The representation also consumes:

- Incoming return-related execution state that determines the first indirect-call target.
- An incoming byte used in early stores.
- An incoming integer used in an early shifted call argument.
- Additional result state from calls, beyond a conventional single return value.
- Named globals and memory at computed addresses.

The four explicit inputs therefore do not define a complete invocation fixture.

### Results, ownership, and preconditions

No explicit return value or normal-return path is represented. Outputs are memory interactions, shared-state updates, and indirect-call interactions.

Execution requires an environment that supplies compatible call targets and calling conventions and permits every reached memory access. No supported address range, finite buffer size, alignment guarantee, or null-input rejection rule is established.

No ownership transfer, allocation obligation, release obligation, or pointer-lifetime guarantee is established. Unknown callees may affect ownership or memory validity.

### Width and arithmetic model

Explicit byte and halfword stores retain 8 and 16 bits respectively. Represented word accesses are 32 bits. Some call results are represented as 64 bits, with their lower and upper 32-bit halves consumed separately.

Unsigned right shifts support logical bit-extraction conclusions. Numerical results involving signed-looking left shifts, multiplication, pointer conversion, or overflow are conditional on a compatible 32-bit bit-vector interpretation. Address width and machine overflow semantics remain unresolved.

## Behavior

### Ordering and observation rules

Execution is predominantly a fixed sequence, followed by an unconditional loop. No ordinary validation branch, recoverable-error branch, or early return is visible.

Calls are observable boundaries with unknown effects. They must not be assumed to preserve globals, retain pointer validity, return normally, or avoid allocation and release.

A retained observation and a fresh memory read are different inputs to subsequent behavior. In particular:

- Clearing a global does not establish the value of a later read after calls.
- A retained value remains the operand identified by the representation, even if its source global subsequently changes.
- Distinct reads cannot be merged merely because they name the same global.
- Potential aliasing also matters when no call intervenes between accesses.
- Repeated stores remain separate events, even when their destinations and values coincide.

These rules describe represented access order, not synchronization, atomicity, or a portable concurrent-memory model.

### Initial call-driven activity

The first indirect target depends on incoming execution state. Subsequent targets are represented through fixed numerical derivations, without supplied dependency identities.

The opening region contains repeated call chains. Some 32-bit results are shifted left by two before being passed onward. Early byte destinations include a result shifted left by 23 and later results shifted left by three. Their stored byte comes from hidden incoming state.

At two later points in this opening region, a result shifted left by 14 supplies two equal call arguments. The apparent repetition does not justify merging calls or assigning a common semantic role.

### Early halfword stores

Let the numerical address input be \(P\), and the halfword input be \(H\). These labels describe contract inputs, not additional storage objects.

The first two halfword stores write:

- \(H\) at numerical address \(2P\).
- The low 16 bits of \(P\) shifted left by 15 at address \(P\).

Eight ordered pairs follow. Each pair first writes at \(128P\), then at \(64P\).

For the first four pairs, the \(128P\) store contains \(H\). For the final four pairs, it contains zero. The first companion store at \(64P\) contains the earlier shift-by-15 value; the remaining seven companion stores contain the low 16 bits of \(P\) shifted left by seven.

Thus the group contains eighteen represented halfword stores. It is not a contiguous fill or copy.

### Shared-base clearing: separate reads and exact store order

The clearing-base global, identified as `iRam0881b084` in the supplied representation, is read three separate times:

| Observation | Subsequent use |
|---|---|
| First read | Retained for the later large-scale destinations. |
| Second read | Forms the destination scaled by 32. |
| Third read | Forms the destination scaled by 64. |

After those observations, six 16-bit zero stores occur in this order:

1. Third observed value multiplied by 64.
2. Second observed value multiplied by 32.
3. First, retained value multiplied by 1,048,576.
4. That same retained value multiplied by 524,288.
5. The retained value multiplied by 1,048,576 again.
6. The retained value multiplied by 524,288 again.

There is no represented intervening call within this group. Nevertheless, the three reads are distinct observations, not one contractual snapshot. The second and third observations are made before the first store.

Only after those six stores is `_Reset` assigned zero. Further `_Reset` zero assignments appear later, separated by calls and memory activity. The label does not establish hardware-reset semantics or a complete storage layout.

### Call-derived halfword activity

The middle region alternates call sequences with halfword-store groups. Represented 64-bit call results have their two 32-bit halves separated for later arguments and address calculations. Whether these are scalar returns, paired result registers, or calling-convention artifacts is unknown.

Common destination shapes include:

- Twice a call-derived quantity shifted left by 16.
- That shifted quantity plus a displacement obtained from its low 24 bits shifted right by 14.
- The shifted quantity itself.
- A further scaled quantity plus another call result.

Values include zero, narrowed address-derived values, and retained values from earlier groups. Repeated writes and their intervening calls remain significant.

Under 32-bit bit-vector arithmetic, shifting a quantity left by 16 clears its low halfword. Consequently, some later narrowed shifted values are zero. Such arithmetic facts do not establish that the resulting destinations are valid.

A later clearing group explicitly derives destinations from zero-valued retained quantities. It contains twelve represented 16-bit zero stores to numerical address zero, followed by another `_Reset` zero assignment. These are writes, not null checks or conditional no-ops.

Subsequent groups clear destinations supplied by ordinary or additional call-result state, including repeated stores at a supplied numerical address and twice that address.

### Byte-directed and word-field activity

The later region repeatedly loads an unsigned byte and uses its value plus 17 as a byte-store destination. Such destinations range from 17 through 272 inclusive. This bound does not cover stores whose destinations come directly from wider values.

Word accesses frequently use displacement 20 from a scaled quantity. Other represented displacements include 1, 4, 12, 17, 28, and 68.

The evidence supports individual access shapes, not a common validated structure:

- A byte at displacement 1 is not established to be a pointer-sized field.
- Some 32-bit reads at displacement 4 are narrowed to a byte for storage.
- Some retained addresses survive multiple intervening calls before reuse.
- Some computed positions advance by eight; others are replaced by call results or byte-derived values.
- No accompanying bounds checks are visible.

Two later byte-store pairs write the same narrowed value first at displacement 17 and then at displacement 1 from their respective computed bases.

### `_NotUsed`: retained observations and independent rereads

An early assignment to `_NotUsed` evaluates to zero from an explicitly zero-valued retained quantity. Numerous calls and memory accesses occur before the next meaningful observation; that observation is not established to yield zero.

The distinct uses are:

**Retained value for a shifted word store.** After a computed 32-bit store, `_NotUsed` is read and retained. Calls follow, including a represented 64-bit result and further call-result processing. A later 32-bit store at a call-derived destination scaled by four plus 20 receives the retained observation shifted left by five. It does not receive a fresh global read at store time.

**Explicit clear, then post-call observation.** Much later, `_NotUsed` is explicitly cleared. A call sequence follows, then a computed 32-bit zero store. Only afterward is `_NotUsed` read again. This observation is retained across further calls and supplies a narrowed byte store, shifted call arguments, and a later byte extracted by logical right shift by 22.

**Independent destination observation.** After further calls and the retained `Reset_1` use described below, another computed word store occurs. `_NotUsed` is then independently reread. This new observation, multiplied by 33,554,432, forms a retained destination base. Following more calls, a 32-bit value is stored at that base plus 20.

The initial read, post-clear read, and destination-forming reread are separate observations. Neither the preceding zero assignments nor another snapshot may replace them.

### `Reset_1`: direct destinations and a retained address operand

Three distinct named-global observations are meaningful:

- An earlier read selects a byte destination at its observed numerical value plus 17; zero is stored there. Its retained value also participates in subsequent calls and a later computed byte read.
- Following the later `_NotUsed` clear and post-call observation, a fresh `Reset_1` read directly selects another destination plus 17. That byte store receives the low byte of the retained `_NotUsed` observation.
- After additional calls, another fresh `Reset_1` read selects a destination plus 17 for the byte obtained from that same retained `_NotUsed` value shifted right by 22.

The third `Reset_1` observation is retained across another call sequence. A 32-bit read then occurs at its numerical value multiplied by 64. That loaded word is stored at a destination equal to four times the word plus 20.

Only after this computed store does the independent `_NotUsed` destination-forming reread occur.

The direct global observations are not the same as the separate computed byte reads at displacement 1. Exact declared widths and overlap of `Reset_1` storage remain unresolved.

### `_DAT_00000044`: three named observations, plus a separate computed read

A retained computed pointer is used to locate a 32-bit value, which is shifted left by ten. A byte at that pointer plus 17 is then assigned 8.

After the byte-8 store, the first named `_DAT_00000044` read supplies a call argument. Following that call and further calls, the byte at the retained pointer plus 17 is assigned 5. A second named read then supplies another call argument.

The two observations are separated by calls and the byte-5 store. They need not agree.

Much later, a third named `_DAT_00000044` read supplies the value for a 32-bit store at eight times a newly obtained call result plus 20.

A separate subsequent operation reads a 32-bit value at a **computed address plus 68** and stores it at another call-derived destination scaled by four plus 20. Its base is obtained by masking the earlier unsigned call result to its low 30 bits and shifting right by 20; under the stated width model, that base ranges from 0 through 1,023.

The computed displacement-68 read is not another unconditional read of the named global. Even if a particular invocation makes their addresses coincide, it remains a separate observation after intervening calls.

### Remaining shared-state update and repeating tail

A logical right shift by 18 of an unsigned 32-bit call result is assigned to `_SupervisorCall` and passed to later calls. The reduced value ranges from 0 through 16,383. Shifting that reduced retained value right by 19 yields zero.

Before the final loop, a call result shifted left by two supplies an initial byte store. Its destination is selected by an unsigned byte read at numerical address 1, plus 17.

Each complete tail iteration contains ten represented indirect calls, split into two groups of five. Between those groups, a fresh unsigned byte is read at address 1 and selects another destination plus 17. The stored byte is obtained by shifting a retained unsigned quantity right by 22 and retaining eight bits.

The first iteration uses the quantity retained from loop entry. At the end of the iteration, that particular retained quantity is explicitly set to zero. Subsequent iterations therefore write zero at this store, although the freshly selected destination may change. Another call result shifted left by two supplies a separate argument for the next iteration.

No condition exits the loop. A fault, nonreturning callee, or external termination is not a normal return from this routine.

## Side effects

Established effects include indirect calls, byte and word reads, byte/halfword/word writes, repeated stores, named-global observations and assignments, low-address accesses, and potentially indefinite execution.

There is no established transaction boundary, rollback, idempotence, atomicity, synchronization, or thread-safety guarantee.

Computed destinations may overlap each other, input storage, or named globals. Mixed-width aliasing and byte order are unresolved. A write may therefore affect a later named-global observation or computed read.

No explicit allocation or release operation is identifiable in the body. Unknown callees may nevertheless allocate, release, invalidate pointers, or alter ownership.

No explicit error result, diagnostic, exception handler, or cleanup path is represented. Environmental failures are not translated into a documented routine-level error.

## Dependencies

The supplied identity map identifies only F-e7efd3ff5f4b. No opaque function IDs are supplied for its indirect callees; none are invented here.

Unidentified call interfaces include zero through four represented arguments, 32-bit results, represented 64-bit results, and additional result state subsequently used as integers or addresses.

Dependency identities, argument contracts, global effects, ownership effects, and termination behavior are **documented_only**. Similar-looking call sites must not be assumed to share a dependency, and different target calculations do not establish different semantic roles.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes that preceding operations complete and relevant accesses are permitted.

### Halfword input and narrowing

A halfword input of hexadecimal BEEF produces BEEF at each early operation specified to store that input.

Under 32-bit bit-vector arithmetic, an address value of 3 shifted left by 15 and narrowed to 16 bits produces hexadecimal 8000. Address value 2 produces zero.

### Clearing-base observations

If the three clearing-base reads observe 1, 2, and 3 respectively, the six halfword-zero destinations are, in order:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

Using 1 for all six calculations would lose the separate observations.

### Retained `_NotUsed` value

If the retained shift-by-five observation is 7, and intervening calls change `_NotUsed` to 9, the later word store receives 224 under the stated arithmetic model, not 288.

After the later explicit clear, calls may cause the next observation to be 3. Further calls may make the destination-forming reread 4. The latter selects base 134,217,728, independently of the retained value 3.

### Retained `Reset_1` value

If the third `Reset_1` observation is 6, its byte store targets address 23. After intervening calls, the retained observation selects the 32-bit read at address 384, even if the global has since changed.

### Independent named and computed word reads

If the first two `_DAT_00000044` reads observe 10 and 20, their respective calls receive those different values. A later named observation of 30 supplies the specified word store. A subsequent computed displacement-68 read may supply 40; it must not be replaced with 30.

### Byte selection and tail transition

A relevant unsigned-byte observation of 255 selects address 272; zero selects address 17.

If the initial retained tail quantity is hexadecimal 00400000, the first extracted-byte store writes 1. Later iterations write zero at that operation. Every iteration rereads address 1 to select its destination.

### Noncompletion

If the tail is reached, every call returns, and memory accesses remain permitted, execution continues indefinitely. A normal return contradicts the represented control flow.

## Uncertainties

The following remain **documented_only**:

- Application purpose and executable accuracy of the representation.
- Hidden entry-state requirements and architecture-specific calling convention.
- Callee identities, memory effects, ownership effects, and termination.
- Address width and overflow semantics for numerical address transformations.
- Complete declarations, widths, and overlapping layouts of named globals.
- Alignment, accessibility, and lifetime of computed destinations.
- Meaning of zero-address and other low-address accesses.
- Byte order, concurrency, interrupts, and asynchronous mutation.
- Reachability of every represented operation in an actual invocation.

No unresolved point is resolved merely from a global’s name or from an earlier clearing operation.

## Evidence

Established claims derive from the supplied static body and identity map: explicit input widths, represented access widths, retained-value uses, separate named-global reads, ordered clearing stores, call boundaries, and unconditional tail repetition.

The supplied warnings report omitted regions classified as unreachable and overlapping global symbols. These limit conclusions about exhaustive reachability and object layout; they do not establish additional behavior.

Initialization-like intent is inferred from clearing and control-value writes only.

No runtime tests, executable inspection, dependency inspection, memory tracing, or architecture validation have been performed.
