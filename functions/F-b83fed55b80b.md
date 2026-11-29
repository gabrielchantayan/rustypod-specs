<!-- Trusted provenance: F-b83fed55b80b; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b83fed55b80b

## Purpose

F-b83fed55b80b transforms a five-word state in place using one or more consecutive sixteen-word input blocks. Each block undergoes an eighty-round, 32-bit mixing transformation, followed by addition of the resulting five working words into the stored state.

The established structure resembles a SHA-0 compression operation: five working words, an unrotated XOR message expansion, four groups of twenty rounds, and additive feed-forward. That identification is **inferred intent**, not a complete algorithm guarantee. The supplied material does not establish the values of the four external words used as round constants.

This operation is a block transform, not a complete message-hashing interface. It does not visibly perform message padding, byte-length accounting, initial-state selection, byte-order conversion, or digest serialization.

## Interface

### Inputs

| Input | Meaning | Required storage |
|---|---|---|
| State reference | Address of an ordered five-word mutable state | Five readable and writable 32-bit unsigned words, totaling 20 bytes |
| Block reference | Address of consecutive sixteen-word input blocks | At least sixteen readable 32-bit words per block actually processed, totaling 64 bytes per block |
| Count | Signed block-count control value | Interpreted as a signed integer; the supplied representation is consistent with 32 bits |

The five state words are designated \(H_0,\ldots,H_4\). These are mathematical contract labels, not implementation identifiers.

Within each input block, the sixteen words are designated \(M_0,\ldots,M_{15}\). Word \(M_i\) occupies byte offset \(4i\) from that block’s beginning, under the established 32-bit word interpretation.

The block interface accepts words, not a serialized byte stream. The supplied material does not establish the target’s native byte order or a required external byte encoding.

### Output

There is no explicit return value or success indicator. The output is the updated five-word state.

The block reference and count are passed by value. Internal advancement of the block position and decrement of the count do not update corresponding caller-held variables.

### Preconditions

For defined ordinary operation:

- State storage must remain readable and writable throughout the call.
- Every input block reached by the operation must remain readable until its reads complete.
- References must satisfy the platform’s requirements for 32-bit word access.
- Address advancement through the required blocks must remain valid.
- External round-constant storage must be readable.
- Concurrent mutation must not invalidate the memory-access and arithmetic assumptions.

No input validation is visible. A zero or negative count does **not** establish that either reference may be null.

Disjoint state and input storage is the straightforward usage model. Overlap is not explicitly rejected, but its effects follow the actual read/write timing described below; it must not be treated as equivalent to an immutable snapshot of all input blocks.

## Behavior

### Arithmetic domain

All state words, message words, expanded words, and round results use unsigned 32-bit arithmetic.

- Addition and subtraction reduce modulo \(2^{32}\).
- Right shifts are logical.
- Bitwise operations apply independently to all 32 bit positions.
- A left rotation by five positions is denoted \(\operatorname{ROL}_5\).
- A left rotation by thirty positions is denoted \(\operatorname{ROL}_{30}\), equivalent to a right rotation by two.

The displayed shift-and-multiply forms establish rotations within this width. They do not imply checked arithmetic or a wider intermediate result that survives assignment.

Count arithmetic is separate: it is signed control arithmetic, with the minimum signed value requiring the qualification in **Uncertainties**.

### Initial state acquisition

Before the first block’s mixing begins, the operation reads the state words in this displayed order:

1. \(H_3\)
2. \(H_4\)
3. \(H_2\)
4. \(H_0\)
5. \(H_1\)

These values initialize the five-word working state in logical order \((H_0,H_1,H_2,H_3,H_4)\).

There is no preceding count check. The first block is entered after these reads regardless of whether the supplied count is positive, zero, or negative.

### Message acquisition and expansion

For stable, ordinary input memory, each block supplies the first sixteen words of an eighty-word message schedule:

\[
W_t=M_t,\qquad 0\leq t<16.
\]

The remaining words are determined by:

\[
W_t=W_{t-3}\oplus W_{t-8}\oplus W_{t-14}\oplus W_{t-16},
\qquad 16\leq t<80.
\]

There is **no rotation** of this XOR result. Substituting the rotated schedule associated with SHA-1 would change the behavior.

The input is not acquired as a single sixteen-word snapshot. The displayed source-level access order is:

\[
M_0,\ M_2,\ M_1,\ M_3,\ M_4,\ldots,M_{15},\ M_0,\ M_1.
\]

The final two entries are rereads:

- The first read of \(M_0\) contributes to round 0. Its reread contributes to \(W_{16}\).
- The first read of \(M_1\) contributes to round 1. Its reread contributes to \(W_{17}\).
- Other original block words used in expansion are retained from their earlier reads.

Consequently, the compact schedule equations above describe stable memory. If the first two input words change between their reads, the schedule expansion can use values different from those consumed by rounds 0 and 1. There is no visible consistency check.

All direct reads of the current block finish before that block’s state write-back. The expanded schedule is computed internally; it is not written into the caller’s input buffer.

### Eighty-round transformation

The five working words are designated \((A,B,C,D,E)\), initially equal to the logical incoming state.

Each round \(t\) is defined by the simultaneous mathematical relation:

\[
(A',B',C',D',E')
=
\left(
\operatorname{ROL}_5(A)+f_t(B,C,D)+E+W_t+K_t,\;
A,\;
\operatorname{ROL}_{30}(B),\;
C,\;
D
\right)
\pmod{2^{32}}.
\]

Only the first component requires modular addition; the notation expresses a simultaneous state transition rather than an ordering of assignments.

The round phases are:

| Rounds | Mixing function \(f_t(B,C,D)\) | Constant contribution |
|---|---|---|
| 0–19 | \((B\land C)\lor(\neg B\land D)\) | First external word, added |
| 20–39 | \(B\oplus C\oplus D\) | Second external word, added |
| 40–59 | \((B\land C)\lor(B\land D)\lor(C\land D)\) | Third external word, added |
| 60–79 | \(B\oplus C\oplus D\) | Fourth external word, subtracted |

For the final phase, \(K_t\) is the additive inverse modulo \(2^{32}\) of the fourth external word. The operation visibly subtracts that word. No particular numeric value is established.

The external words appear as per-round reads in the supplied representation. It is not established that the operation snapshots each constant once for the entire call. A reference calculation using four fixed numeric constants therefore requires those external values to remain stable.

### Feed-forward and write-back

After the eighty rounds, the final working words are added into the five state words.

In ordinary nonconcurrent operation:

\[
(H'_0,H'_1,H'_2,H'_3,H'_4)
=
(H_0+A,\ H_1+B,\ H_2+C,\ H_3+D,\ H_4+E)
\pmod{2^{32}}.
\]

The stored addends are reread from caller state storage at write-back time. They are not exclusively the initial state values cached before mixing.

The displayed state-memory order is:

1. Read state word 0, add the final \(A\), and write word 0.
2. Read state word 1, add the final \(B\), and write word 1.
3. Read state word 2, add the final \(C\), and write word 2.
4. Read state word 3, add the final \(D\), and write word 3.
5. Read state word 4, add the final \(E\), and write word 4.

The five-word update is not shown as atomic. An interruption or fault during write-back can therefore leave only an initial portion updated.

For another block in the same call, the working state starts from the updated values just calculated. There is no new five-word initialization read at the next block’s entry, although the next feed-forward again reads the stored state.

### Count and block progression

After completing and storing one block’s result, the operation decrements its internal signed count by one.

- If the decremented value is less than one, the operation returns.
- Otherwise, the block position advances by sixteen words, or 64 bytes, and the next block is processed.

For counts whose decrement is representable, the resulting block count is:

| Supplied count | Blocks processed |
|---|---:|
| Positive \(n\) | \(n\) |
| Zero | 1 |
| Negative, above the minimum signed value | 1 |

There is no advance to a further input block after the final processed block.

A positive count is therefore a block count, not a byte count or word count. Zero is not an empty-operation request.

## Side effects

### Caller-visible storage

The operation explicitly writes only the five-word state region. It writes all five words once for each completed block.

It contains no explicit input-buffer stores. If the state region overlaps input storage, however, state stores can change bytes also belonging to that storage.

In particular:

- Current-block input reads precede current-block write-back, so those stores do not affect already acquired current-block words.
- Stores overlapping a later block can alter the input that a subsequent iteration reads.
- Input immutability cannot be claimed globally when state and input overlap.

### Ownership and resources

The visible body performs no allocation, deallocation, ownership transfer, file access, logging, or callback invocation. Caller storage remains caller-owned.

Internal working values are temporary. No explicit clearing of those values is shown.

### Errors and partial progress

There is no explicit error path, bounds check, null check, alignment check, or status result.

Invalid memory access behavior is platform-dependent and is not converted into a defined function-level error. No rollback is shown:

- Earlier blocks may already have updated the state before a later block fails.
- A failure during write-back may leave a partially updated state.
- A zero count still exposes the state and first input block to memory access.

The operation provides no visible synchronization. The contract does not promise a coherent result under concurrent writes to state, input, or external constant storage.

## Dependencies

### Function dependencies

No function calls are visible in the supplied body. There are therefore no external function dependencies to identify by opaque function ID.

### Data dependencies

Four external word-valued data locations contribute to the four round phases. Their numeric contents, initialization, mutability, and storage protection are not supplied.

Their established roles are:

1. Additive contribution in rounds 0–19.
2. Additive contribution in rounds 20–39.
3. Additive contribution in rounds 40–59.
4. Subtractive contribution in rounds 60–79.

These dependencies prevent an unconditional numeric output vector from being established from the supplied material alone.

The operation also depends on platform word-access behavior, the target interpretation of the signed count, and valid caller-provided storage.

## Acceptance examples

These are conditional acceptance criteria derived from static evidence. They are not reports of executed tests.

### One block with established constants

Given five valid state words, sixteen stable input words, a count of one, and four known stable external words:

- Exactly one eighty-round transformation is applied.
- Message expansion uses the unrotated four-way XOR relation.
- The final five working words are added modulo \(2^{32}\) into state storage.
- No second input block is read.
- The function produces no explicit return value.

A reference calculation using those same external words and word values must produce the same five stored results.

### Zero is not a no-op

Given valid state and first-block storage, stable constants, and a count of zero, the resulting state must equal the result for a count of one with otherwise identical conditions.

An implementation that returns without reading or updating the state for zero does not match the supplied behavior.

### Ordinary negative count

Given a count of \(-1\), valid storage, and stable data, exactly one block is processed before return.

The minimum representable signed count is excluded from this example because its decrement requires an additional arithmetic-semantics assumption.

### Two consecutive blocks

Given a positive count of two and disjoint stable input storage containing two blocks:

- The first block begins at the supplied input address.
- The second begins 64 bytes later.
- The second block uses the state produced by the first.
- Both blocks complete their own five-word write-back.

Under stable external constants and no intervening modification, this result must match two successive one-block invocations using the corresponding blocks and the shared state.

### Modular arithmetic

If a feed-forward addition exceeds \(2^{32}-1\), the stored result is its low 32 bits. It must not saturate or report overflow.

Likewise, the final phase’s subtraction wraps modulo \(2^{32}\). Replacing subtraction with an unrelated positive constant is acceptable only if that constant is proven to be the same modular additive inverse.

### Input overlap with a later block

If state storage overlaps the second block of a two-block input, first-block state write-back can modify words subsequently read as second-block input.

A calculation that snapshots both blocks before any state writes is not generally equivalent.

### Unsupported numeric-vector claim

A claimed SHA-0 test vector is not unconditional acceptance evidence here. It becomes applicable only after the external constants, initial state, and input word encoding have been established to match that vector’s assumptions.

## Uncertainties

The following items are **documented_only**, not filled in by assumption:

- **External constant values:** Their phase roles are established; their numeric values are absent.
- **Algorithm identity:** SHA-0 compression is strongly suggested by structure. Full identity remains conditional on the external constants and platform interpretation.
- **Byte order:** Word offsets are established, but conversion from external message bytes to input words is not.
- **Exact target widths:** The supplied representation supports 32-bit unsigned word arithmetic. Independent target type and ABI information is absent, particularly for the signed count.
- **Minimum signed count:** For a signed 32-bit count of \(-2^{31}\), decrementing after the first block exceeds the signed range. Under wrapping machine subtraction, it becomes the maximum positive count and continues; under language-level signed-overflow semantics, no portable result follows. The supplied material does not settle this distinction.
- **Physical access ordering:** Explicitly sequenced source-level reads and writes are described above. The representation does not establish instruction-level ordering, speculative accesses, atomicity, or ordering among operands within one expression.
- **Volatile or device memory:** No volatile-access or memory-mapped-device contract is established.
- **Concurrency and aliasing guarantees:** No synchronization or declared non-aliasing requirement is supplied.
- **Invalid-reference outcomes:** Fault type, exception delivery, and process-level consequences are platform matters.
- **Security properties:** No constant-time, side-channel, collision-resistance, or secure-erasure guarantee is established.

## Evidence

### Established static evidence

The supplied function body shows:

- Five initial state-word reads before an unconditional first block.
- Sixteen-word block consumption, including rereads of the first two words.
- Eighty rounds arranged in four twenty-round phases.
- Thirty-two-bit rotation and modular mixing behavior.
- Message expansion by four-way XOR without an added rotation.
- Three externally supplied additive phase words and one externally supplied subtractive phase word.
- Ordered, per-word feed-forward reads and writes.
- Count decrement and termination testing only after state write-back.
- Sixteen-word input advancement only when another iteration will occur.
- No visible function calls, explicit allocation, validation, or error return.

### Inferred intent

A multi-block SHA-0-style state-compression primitive is the most direct structural interpretation. Initialization, padding, and final serialization appear to belong outside this operation, but no surrounding interface is supplied.

### Verification status

No runtime tests have been performed. The acceptance examples are static behavioral obligations and conditional reference comparisons, not observed execution results.
