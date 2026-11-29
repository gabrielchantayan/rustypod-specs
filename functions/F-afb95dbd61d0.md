<!-- Trusted provenance: F-afb95dbd61d0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-afb95dbd61d0

## Purpose

F-afb95dbd61d0 transforms a caller-supplied five-word chaining state using consecutive 64-byte input blocks. Each block undergoes an 80-round transformation, followed by addition of the resulting five working words into the caller’s state.

The structure is consistent with a SHA-1 compression operation: big-endian message words, a rotate-and-XOR message expansion, four groups of 20 rounds, and five-word feed-forward. **Identification as standard SHA-1 is conditional**, because the supplied material references four external arithmetic values without providing their contents.

This function is a block transformer, not a complete message-hashing interface. It does not establish an initial state, pad a message, append its length, buffer an incomplete block, or serialize a digest.

The block loop executes before testing the remaining count. Consequently, a count of zero does **not** request a no-op.

## Interface

The interface has three inputs and no explicit return value.

| Input | Interpretation | Required storage |
|---|---|---|
| State | Pointer to five consecutive unsigned arithmetic words, updated in place | Five readable and writable 32-bit words under the width model below |
| Input blocks | Pointer to bytes consumed in consecutive 64-byte blocks | At least 64 readable bytes for every block actually processed |
| Block count | Signed count controlling repetition | Positive values request that many blocks; nonpositive values require the qualifications below |

The observable output is the updated state. No separate digest buffer, byte count, status, or error value is returned.

### Width and representation

The transformation is specified here over unsigned 32-bit words and 8-bit bytes. Its rotations and truncating arithmetic consistently exhibit that width. The exact underlying type definitions and target ABI are not independently supplied; the width model is therefore an explicit prerequisite for the numerical contract.

State words occupy consecutive word positions, with logical indices 0 through 4. Under the 32-bit model, these positions begin at byte offsets 0, 4, 8, 12, and 16. State words are accessed as native unsigned words, not decoded from a prescribed byte order.

Input blocks have a separate, explicit layout: each group of four bytes is interpreted in big-endian order, independently of the native state representation.

### Preconditions

For a normal, deterministic call:

- The state must remain readable and writable throughout execution.
- Every input byte actually consumed must remain readable.
- State storage must satisfy the target’s requirements for word access.
- Pointer advancement through the requested blocks must remain valid.
- No concurrent actor may modify the state, relevant input bytes, or external arithmetic values during the call.
- State and input should be disjoint when the intended result is compression of an immutable byte sequence.

There are no visible checks for these conditions. Null pointers, insufficient buffers, unsuitable alignment, and invalid pointer arithmetic have no specified recovery behavior.

The function does not require word-aligned input at the level of the supplied operations: input words are assembled from byte accesses. Target-specific access constraints remain outside the supplied evidence.

## Behavior

### Entry and block selection

Before entering the block loop, the function reads all five state words into working storage. The displayed order of those word reads is:

1. State word 2.
2. State word 3.
3. State word 4.
4. State word 0.
5. State word 1.

The first block is processed unconditionally. For a positive count \(n\), normal completion processes exactly \(n\) blocks at input offsets \(0,64,\ldots,64(n-1)\).

For zero, the function processes one block, decrements the count to −1, and stops.

For a negative count whose decrement remains representable in the signed count type, it also processes one block and stops. The minimum signed value is a separate arithmetic uncertainty, described below.

The count is passed by value. No caller-visible count field or input cursor is updated.

### Block interpretation

Each block supplies sixteen initial message words. For word index \(i\), where \(0 \leq i < 16\), the four bytes beginning at block offset \(4i\) represent:

\[
W_i =
2^{24}b_{4i}
+2^{16}b_{4i+1}
+2^8b_{4i+2}
+b_{4i+3}.
\]

Thus the bytes 01, 23, 45, 67 represent the word 0x01234567.

The input-word groups are assembled in ascending block-offset order, interleaved with the early round computations. All 64 bytes of the current block are read before its state feed-forward writes begin.

The expressions do not establish a portable ordering of the four individual byte reads within one word assembly. This contract does not require, for example, the most significant byte to be read before the least significant byte.

No input bytes beyond the current block are needed to complete that block’s arithmetic.

### Message expansion

The sixteen input words define an 80-word logical message schedule. For indices 16 through 79:

\[
W_t =
\operatorname{ROL}_{32}
\left(
W_{t-3}\oplus W_{t-8}\oplus W_{t-14}\oplus W_{t-16},
1
\right).
\]

Here, \(\oplus\) is bitwise exclusive OR, and \(\operatorname{ROL}_{32}\) is rotation within exactly 32 bits.

This is a mathematical description of the transformation, not a requirement to allocate an 80-word array. The supplied body retains and reuses intermediate values rather than exposing a schedule buffer.

### Round transformation

At the start of each block, the working state consists of five ordered 32-bit words, denoted \(A,B,C,D,E\). For the first block, these are the entry state words. For subsequent blocks, they are the preceding block’s feed-forward results.

Each round produces the following mathematical state:

\[
(A',B',C',D',E') =
\left(
\operatorname{ROL}_{32}(A,5)
+f_t(B,C,D)+E+W_t+k_t,\;
A,\;
\operatorname{ROL}_{32}(B,30),\;
C,\;
D
\right).
\]

Every addition, subtraction, and intermediate arithmetic result is interpreted modulo \(2^{32}\). Right shifts used to form rotations are logical shifts of unsigned words.

The round functions and external arithmetic dependencies are:

| Round indices | Boolean function \(f_t(B,C,D)\) | Arithmetic contribution |
|---|---|---|
| 0–19 | \((B\land C)\lor(\lnot B\land D)\) | Add the first external word |
| 20–39 | \(B\oplus C\oplus D\) | Add the second external word |
| 40–59 | \((B\land C)\lor(B\land D)\lor(C\land D)\) | Add the third external word |
| 60–79 | \(B\oplus C\oplus D\) | Subtract the fourth external word |

Complement in the first group is restricted to 32 bits.

For stable external values, let those four words be \(K_0,K_1,K_2,Q\). Then \(k_t\) is respectively \(K_0,K_1,K_2,-Q\), with negation interpreted modulo \(2^{32}\).

The subtraction in the final group is significant. The supplied material does not establish that the fourth external word is directly the familiar additive constant of any named algorithm.

### Feed-forward and chaining

After round 79, the final working words are added to the state words at the state pointer:

\[
H_i^{\text{new}} =
H_i^{\text{read at feed-forward}} + V_i
\pmod {2^{32}},
\]

where \(V_0,\ldots,V_4\) are the final \(A,B,C,D,E\).

Feed-forward occurs in increasing state-word order. For each position, the function reads that state word, adds the corresponding working result, and writes the sum before proceeding to the next position:

- Read and write word 0.
- Read and write word 1.
- Read and write word 2.
- Read and write word 3.
- Read and write word 4.

These are fresh reads of caller storage, not merely additions to a permanently preserved entry snapshot. With exclusive ownership of the state during the call, the read values are the state that began the current block.

The five sums are also retained as the next block’s working state. The function does not repeat the initial five-word loading sequence between blocks.

Only after all five stores does it decrement the remaining count and decide whether another block is required.

## Side effects

### Caller-visible memory

The function directly writes only the five state words. For each completed block it performs five feed-forward state stores.

It does not directly write through the input-byte pointer. If state and input overlap, however, state stores can change bytes that are also part of the input region:

- Current-block bytes have already been consumed before those stores.
- Bytes belonging to a later block can be changed before that later block is read.
- Therefore, overlapping storage need not behave like compression of a snapshot of the original input.

A general overlap guarantee is not established. Disjoint storage is the safe precondition for ordinary block-processing use.

### Ownership and lifetime

The function neither visibly allocates nor releases memory. It does not transfer ownership of either pointer and does not visibly retain either pointer after return.

The caller remains responsible for storage lifetime, capacity, and synchronization.

### Other effects and failure behavior

The body reads four external arithmetic data locations. No writes to those locations are shown.

There are no visible function calls, callbacks, file operations, network operations, or explicit error-reporting paths.

State updates are not transactional. There is no rollback if execution fails during a later block or between the five stores of one block. The supplied evidence does not establish which partial changes remain observable after an invalid access or other execution fault.

## Dependencies

No called function dependency appears in the supplied body. Accordingly, there is no external function behavior to identify by an opaque function ID.

The transformation depends on four externally stored arithmetic words:

| Dependency | Role | Established | Not established |
|---|---|---|---|
| First external word | Added in rounds 0–19 | Its arithmetic use | Its numeric value |
| Second external word | Added in rounds 20–39 | Its arithmetic use | Its numeric value |
| Third external word | Added in rounds 40–59 | Its arithmetic use | Its numeric value |
| Fourth external word | Subtracted in rounds 60–79 | Its arithmetic use and sign | Its numeric value |

The supplied expressions refer to these data locations throughout the round groups. They do not establish whether the underlying implementation loads them repeatedly, caches them, or treats them as immutable data.

The compact mathematical contract assumes stable values for the duration of a call. If these locations can change concurrently, the exact values observed and their ordering relative to byte reads are **documented_only** unknowns.

## Acceptance examples

These are conditional acceptance criteria derived from static inspection. They are not reports of executed tests.

### One-block transformation

Given valid disjoint storage, stable external words, and a count of 1, the function must consume exactly one 64-byte block and update the five state words according to the 80-round transformation and feed-forward above.

It must not initialize the state or insert padding.

### Big-endian input decoding

Given a block whose first four bytes are 01, 23, 45, 67, the first message word must be 0x01234567.

A native little-endian interpretation producing 0x67452301 would not satisfy this contract.

### Zero count still consumes a block

Given valid state storage, at least 64 readable input bytes, and a count of 0, the call must perform one block transformation.

Under the same stable data conditions, its resulting state must equal that of a count-1 call using identical initial state and input. Returning without reading input would not satisfy the observed loop behavior.

### Ordinary negative count

Given a count of −1 and otherwise valid storage, the call must process one block and then stop.

This criterion does not extend the same guarantee to the minimum signed count, whose decrement has unresolved overflow semantics.

### Two-block chaining

Given two consecutive readable blocks and a count of 2, the second block must use the first block’s feed-forward state as its starting working state.

With disjoint storage and unchanged external words, the result must equal two consecutive count-1 calls, where the second call receives the first call’s updated state and a pointer advanced by 64 bytes.

### Modular arithmetic

If a feed-forward state word is 0xFFFFFFFF and its corresponding final working word is 1, the stored sum must be 0x00000000.

Saturating arithmetic or widening the persistent state beyond 32 bits would not satisfy the numerical contract.

### Conditional SHA-1 compatibility

If the external words are:

- First: 0x5A827999.
- Second: 0x6ED9EBA1.
- Third: 0x8F1BBCDC.
- Fourth: 0x359D3E2A.

then subtracting the fourth word contributes 0xCA62C1D6 modulo \(2^{32}\), and the described block transform matches the SHA-1 compression structure.

Under those conditions, starting from the standard SHA-1 initial state and processing the single block containing bytes 61 62 63 80, followed by 59 zero bytes and a final byte 18, should produce these state words:

0xA9993E36, 0x4706816A, 0xBA3E2571, 0x7850C26C, 0x9CD0D89D.

This is a conditional reference expectation, not a verified result from the supplied implementation.

## Uncertainties

- **External numeric values — documented_only.** Their contents are absent. Unconditional standard-SHA-1 compatibility and unconditional numeric output vectors cannot be established.
- **Exact ABI widths — documented_only.** The arithmetic strongly supports a 32-bit word model, but independent type and ABI declarations are unavailable.
- **Minimum signed count — documented_only.** The count is decremented after the first block. At the minimum representable signed value, that decrement is outside the signed range. The supplied material does not resolve whether execution wraps, follows another target behavior, or lacks a defined source-level result.
- **Concurrent access — documented_only.** No synchronization is shown. The contract does not promise a coherent snapshot under concurrent mutation.
- **Fault behavior — documented_only.** No validation or recovery mechanism is shown; precise fault handling is outside the evidence.
- **Fine-grained read ordering — documented_only.** The source-level expressions do not establish individual byte-read order within a word, nor exact ordering of external-data loads relative to all arithmetic and input accesses.
- **Cryptographic intent — inferred.** The structure strongly indicates SHA-1-style compression. A complete hashing API, initialization policy, padding convention, and caller protocol are not established by this function alone.

## Evidence

The supplied body provides static evidence for:

- Five entry state reads and five ordered feed-forward updates per block.
- Sixteen big-endian input words per 64-byte block.
- Rotate-and-XOR expansion through an 80-round schedule.
- Four 20-round Boolean-function groups.
- Addition of three external words and subtraction of a fourth.
- Chaining of feed-forward results across consecutive blocks.
- A post-tested loop that processes a block before checking the decremented count.
- Absence of visible allocation, release, explicit validation, and called functions.

The mathematical contract abstracts those observations into block-level behavior rather than prescribing the supplied arrangement of intermediate calculations.

No runtime tests have been performed. No external data contents, execution traces, independent implementation, or target ABI documentation were available as evidence.
