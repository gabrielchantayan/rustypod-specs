<!-- Trusted provenance: F-5af6fb9bdd85; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-5af6fb9bdd85

## Purpose

F-5af6fb9bdd85 updates a five-word chaining state by compressing consecutive sixteen-word input blocks. Each processed block contributes an eighty-round transformation followed by componentwise, modular addition into the state.

The established operation is compression of already prepared numeric words. It does not initialize the state, pad a message, append a length, swap input bytes, or serialize a digest.

**Inferred intent:** the transformation implements SHA-1 compression when four externally stored arithmetic parameters have the standard values specified under Dependencies. Their actual contents are not supplied, so unconditional identification as standard SHA-1 is not established.

The function processes its first block before testing the block count. In particular, a zero count does not mean “perform no work.”

## Interface

### Arguments and result

| Argument | Meaning | Required accessible extent |
|---|---|---|
| State | Five-word chaining state, read and updated in place | Five consecutive unsigned words |
| Blocks | Beginning of the input-block sequence | Sixteen consecutive unsigned words for each block actually processed |
| Count | Signed block-loop count | Passed by value; decremented after each processed block |

There is no returned value, status code, or updated input pointer. Normal completion is observed through the state updates and return to the caller.

State words are numbered 0 through 4 in increasing address order. Input words within a block are numbered 0 through 15 in increasing address order. Consecutive blocks are separated by sixteen words.

### Widths and representation

The compression transformation operates in a 32-bit word domain:

- Word addition, subtraction, and multiplication used to form rotations are interpreted modulo \(2^{32}\).
- Right shifts of words are logical.
- Rotations retain exactly 32 bits.
- Each state component wraps independently; carry does not propagate between components.

On that word interpretation, State occupies 20 bytes and each input block occupies 64 bytes. The rotation expressions consistently use complementary shifts appropriate to 32-bit words. The supplied representation does not independently establish all target type and ABI properties, including pointer width and the machine width of the signed Count argument.

The function reads numeric words directly. There is no visible byte-order conversion. If a caller begins with a byte sequence, preparation of the required word values is outside this function. The native byte order used to load those words is not established by the supplied evidence.

Count is signed, unlike the compression words. Modular word arithmetic must not be used to justify wraparound of Count.

### Preconditions

Ordinary defined execution requires:

- State storage that supports every five-word read and write described below.
- Blocks storage that supports every input access for the number of blocks actually processed, including the mandatory first block.
- Valid alignment and address calculations under the execution environment.
- Readable storage for the four external arithmetic parameters.
- Defined signed-count decrement behavior.
- Accessible storage for the duration of all relevant accesses.

Stable state, input, and external parameter values, except for the function’s own state updates, are sufficient conditions for the deterministic mathematical contract below. Unsynchronized external mutation is not assigned a deterministic result.

There are no visible checks for null pointers, available length, alignment, overlap, or unsuitable count values.

### Ownership and lifetime

**Ownership is unknown.** The function accesses storage supplied through its arguments. It visibly performs no allocation, release, pointer-retention operation, or ownership-transfer operation.

Neither the supplied function nor the dependency map establishes who owns either region or what broader lifetime agreement applies. The requirement that storage remain accessible during its use is an execution precondition, not evidence of caller ownership.

The input position advances internally when another block is required. That position is not returned or visibly retained after the invocation.

## Behavior

### Processing extent and termination

For a positive Count \(N\), exactly \(N\) consecutive blocks are processed, provided all accesses and arithmetic remain defined.

For Count equal to zero, one block is processed before the function returns.

For a negative Count whose decrement is representable, one block is also processed. The function decrements the count after updating the state, then returns because the resulting value is less than one.

The minimum representable signed count is unresolved: subtracting one exceeds the signed range. No portable one-block guarantee is established for that argument.

The count is not inspected before initial state acquisition or before first-block processing. An invalid Blocks address is therefore not made safe by supplying zero or a negative count.

### Initial state acquisition

Before beginning the block loop, the function reads state words in this explicit order:

**4, 1, 2, 3, 0.**

Those values provide the first block’s initial five-word working state.

For subsequent blocks, the working state begins with the accumulated values produced by the preceding block. The five initial acquisition reads are not repeated at the beginning of each iteration.

This distinction matters if storage is externally modified: subsequent working values are carried internally, while the feed-forward operations described below still read state memory.

### Input acquisition and rereads

Within each block, first acquisition of the sixteen input words follows this order:

**0, 2, 1, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15.**

Two words are subsequently read again:

- Word 0 is reread when constructing expanded schedule word 16. This occurs before completion of round 15, the round using original word 15.
- Word 1 is reread when constructing expanded schedule word 17. This occurs after round 15 and before round 16.

The other original input values needed for expansion are already held internally. No additional input-memory reads for the current block are visible.

All current-block input reads precede that block’s state stores. The input is nevertheless not acquired as a single atomic snapshot. In particular, changes between the two reads of word 0 or word 1 can affect expansion differently from their original round contributions.

These are sequencing properties of the supplied static representation. They do not establish physical instruction scheduling, atomic loads, or synchronization guarantees.

### Mathematical message schedule

For stable input, let \(W_t\) denote schedule word \(t\). These are mathematical labels, not implementation storage identifiers.

The first sixteen schedule words are the sixteen input values. The remaining words satisfy:

\[
W_t =
\operatorname{ROL}_{32}
\left(
W_{t-3}\oplus W_{t-8}\oplus W_{t-14}\oplus W_{t-16},
1
\right),
\qquad 16\leq t<80.
\]

Here \(\oplus\) is bitwise exclusive OR, and \(\operatorname{ROL}_{32}(x,r)\) rotates the 32-bit word \(x\) left by \(r\) positions.

This relation specifies resulting values. It does not require an eighty-word buffer or make a claim about internal storage allocation.

If input words 0 or 1 change between their original acquisitions and rereads, one fixed sixteen-word sequence is insufficient to describe all schedule and round inputs. Concurrent-mutation behavior remains subject to the execution environment’s rules.

### Round transformation

For each block, five mathematical working words \(A,B,C,D,E\) initially equal the five incoming chaining-state components, in order.

For round \(t\), numbered 0 through 79, the next first component is:

\[
T =
\operatorname{ROL}_{32}(A,5)
+ f_t(B,C,D)
+ E
+ W_t
+ K_t
\pmod{2^{32}}.
\]

The resulting five-word tuple is:

\[
\left(
T,\ A,\ \operatorname{ROL}_{32}(B,30),\ C,\ D
\right).
\]

The round function and parameter role are:

| Rounds | Boolean function | Effective arithmetic parameter |
|---|---|---|
| 0–19 | Choose: use each bit of \(B\) to select the corresponding bit of \(C\) or \(D\) | First external parameter |
| 20–39 | \(B\oplus C\oplus D\) | Second external parameter |
| 40–59 | Majority: a bit is set when at least two corresponding operand bits are set | Third external parameter |
| 60–79 | \(B\oplus C\oplus D\) | Additive inverse of the fourth external parameter |

For Choose, a set bit of \(B\) selects \(C\); a clear bit selects \(D\).

The fourth phase **subtracts** its stored parameter. Consequently, its effective additive constant is the stored value’s negation modulo \(2^{32}\), not the stored value itself.

Each round expression refers to its applicable external parameter. A single immutable value per phase is a condition for the fixed-parameter equations, not an established protection supplied by the function.

### Feed-forward and publication

The output state is the componentwise sum of the final working tuple and state words read from memory during publication:

\[
S_i^{\mathrm{out}} =
S_i^{\mathrm{publication\ read}} + V_i
\pmod{2^{32}},
\qquad 0\leq i<5,
\]

where \(V\) is the final working tuple after eighty rounds.

With stable state storage, the publication reads obtain the same incoming state used to begin the block. Without that condition, the function does not substitute a saved initial state for those memory reads.

Publication has this visible order:

1. Read state word 0 and store its accumulated result.
2. Read state word 1 and store its accumulated result.
3. Read state word 2 and store its accumulated result.
4. Read state word 3 and store its accumulated result.
5. Read state word 4 and store its accumulated result.

The first component’s feed-forward expression also contains the final round computation. The evidence therefore supports the mathematical separation into rounds and feed-forward, but not a claim that every final-round operand has necessarily been read before state word 0 is read. Ordering of operand reads within that expression is not established.

The five stores are not an atomic publication. No synchronization or rollback mechanism is visible.

### Continuation

After all five state stores, the signed count is decremented.

If the resulting count is less than one, the function returns. Otherwise, the input position advances sixteen words and another block is processed using the newly accumulated working state.

The function does not read the next block merely to decide whether to continue. The count is not written back to caller-provided storage.

## Side effects

The direct argument-based writes are the five state-word stores per processed block. There are no visible writes through the Blocks argument.

Aliasing can make those state stores modify input storage:

- For the current block, every input read has already occurred before its state stores.
- If State overlaps a later block, publication of an earlier block can change values subsequently read as input.
- Multi-block execution with such overlap need not equal compression of an immutable copy of the original block sequence.

No overlap rejection is visible. Disjoint state and input regions are a sufficient ordinary calling convention, not an enforced restriction or an ownership fact.

The function visibly performs no calls, allocation, deallocation, logging, I/O, or callbacks. Its external arithmetic parameters are read, not directly assigned. No separate caller-visible schedule buffer, message-length field, or message-position counter is maintained.

There is no explicit error result or recovery branch. Invalid storage access may cause an execution-environment-specific failure. If a failure occurs during publication, no rollback of earlier state stores is established.

External mutation, special memory semantics, or aliasing involving the parameter locations can invalidate fixed-value assumptions. Their effects are not resolved by treating those locations as constants.

## Dependencies

### Callable dependencies

No calls to other functions are visible. The supplied dependency map identifies F-5af6fb9bdd85 itself but establishes no additional callable dependency or callee behavior.

### External data dependencies

Four externally stored arithmetic values govern the four round phases:

| Parameter role | Operation | Stored value required for standard SHA-1 |
|---|---|---|
| First | Added in rounds 0–19 | `0x5A827999` |
| Second | Added in rounds 20–39 | `0x6ED9EBA1` |
| Third | Added in rounds 40–59 | `0x8F1BBCDC` |
| Fourth | Subtracted in rounds 60–79 | `0x359C3E2A` |

Negating `0x359C3E2A` modulo \(2^{32}\) produces the standard last-phase additive constant `0xCA62C1D6`.

These numeric values are conditions for SHA-1 compatibility, not observed contents of the external locations. Their initialization, actual contents, mutability, ownership, and lifetime arrangements are not supplied.

## Acceptance examples

These are conditional acceptance criteria derived from static analysis, not executed test results. **No runtime tests have been performed.**

### Prepared single block

Assume valid, stable storage, the standard parameter values above, and initial state:

`67452301 EFCDAB89 98BADCFE 10325476 C3D2E1F0`

Supply Count equal to one and a sixteen-word block with:

- Word 0 equal to `61626380`.
- Word 15 equal to `00000018`.
- Words 1 through 14 equal to zero.

The required resulting state is:

`A9993E36 4706816A BA3E2571 7850C26C 9CD0D89D`

This criterion concerns caller-prepared words. It does not imply acceptance of an unpadded three-byte message or establish the external parameter contents.

### Zero and ordinary negative counts

Under the same storage and parameter conditions, changing Count from one to zero still requires one transformation and the same resulting state.

Changing Count to minus one also requires one transformation: the subsequent decrement produces minus two, which is less than one.

Neither case permits omission of the input block or its memory accesses. These criteria do not extend to the minimum representable signed count.

### Consecutive blocks

For Count equal to two, disjoint storage, and stable external parameters, the final state must equal two successive Count-one invocations:

- The first invocation consumes the first block.
- The second consumes the immediately following sixteen-word block and begins with the first invocation’s resulting state.

No implicit padding, length encoding, or state initialization may be inserted between blocks.

### Subtractive fourth parameter

With the fourth stored parameter equal to `359C3E2A`, the final twenty rounds have effective additive constant `CA62C1D6`.

Storing `CA62C1D6` in the fourth location instead is not an equivalent representation: that value would itself be subtracted.

### Independent modular state components

If a publication read obtains `FFFFFFFF` and the corresponding final working component is `00000002`, the stored component must be `00000001`.

The overflow must not increment a neighboring state component.

### Overlap with later input

Suppose a Count-two invocation has state storage overlapping a word of its second block. If first-block publication changes that word before its second-block acquisition, the second block uses the value present at that acquisition.

Agreement with an untouched copy of the original two-block input is not required.

## Uncertainties

The following remain **documented_only**:

- **Argument-storage ownership and broader lifetime contract:** no owner is identified, and no ownership transfer or retention agreement is established.
- **External parameter contents and management:** the actual values, initialization, storage ownership, and protection against modification are unknown.
- **Target ABI:** pointer width, exact signed-count width, native byte order, and alignment enforcement are not independently established.
- **Minimum-count overflow:** the supplied signed decrement does not establish a portable result when subtracting one exceeds the representable range.
- **Physical memory operations:** static sequencing does not establish exact generated accesses, instruction scheduling, or ordering among operand reads within one expression.
- **Concurrent mutation:** no synchronization, atomicity, or deterministic result under competing writes is established.
- **Memory-access failure:** no particular signal, exception, recovery behavior, or rollback guarantee is established.
- **Surrounding message protocol:** initialization, padding, byte conversion, length accounting, and digest serialization are outside the visible operation.
- **Security and performance:** timing properties, side-channel resistance, and suitability for any security purpose are not established.

## Evidence

This contract is based on the supplied static representation of F-5af6fb9bdd85 and its dependency map.

Established static evidence includes the five initial state reads; sixteen-word block stride; input acquisition order and rereads of words 0 and 1; eighty-round schedule and working-state transformation; four twenty-round phases; three additive external parameters and one subtractive parameter; five ordered state publications; and decrement-and-compare termination after processing.

The absence of visible allocation, release, retention, and transfer operations does not establish ownership of either argument’s storage.

SHA-1 identification is inferred from the mathematical structure. Exact standard behavior remains conditional on external parameter values, the 32-bit word interpretation, and correctly prepared input words.

No implementation access, runtime execution, memory inspection, or tests were performed.
