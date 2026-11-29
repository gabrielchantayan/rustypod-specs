<!-- Trusted provenance: F-130dd0eff8c2; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-130dd0eff8c2

## Purpose

F-130dd0eff8c2 transforms a caller-owned, five-word chaining state using consecutive 64-byte input blocks. Each block undergoes an 80-round, 32-bit transformation, followed by componentwise addition into the state. The updated state becomes the starting state for the next block.

The established behavior is a block-compression operation, not a complete message-hashing interface. It does not initialize the chaining state, add message padding, encode a message length, serialize a digest, or buffer incomplete blocks.

The round structure and unrotated message expansion suggest a SHA-0-style compression function. That identification is inferred intent, not an unconditional algorithm guarantee: the four referenced global values are not supplied.

## Interface

### Arguments

| Argument | Meaning | Required storage |
|---|---|---|
| State | Pointer to five mutable unsigned 32-bit words | At least 20 readable and writable bytes, with the alignment required for native word access |
| Input | Pointer to block bytes | At least 64 readable bytes for each block actually processed |
| Count | Signed block count, represented as a 32-bit integer in the supplied representation | Passed by value |

The function has no return value. Its output is the modified state.

### State layout

The state consists of five consecutive native-representation words:

| Byte offset | Logical component |
|---:|---|
| 0 | \(H_0\) |
| 4 | \(H_1\) |
| 8 | \(H_2\) |
| 12 | \(H_3\) |
| 16 | \(H_4\) |

These are numerical 32-bit state components, not a prescribed big-endian digest byte string. The target’s native byte order governs their in-memory representation.

### Input layout

Each block occupies 64 consecutive bytes. Its first sixteen message words are decoded in big-endian order. For word index \(j\), from 0 through 15:

\[
W_j =
2^{24}B_{4j}
+2^{16}B_{4j+1}
+2^8B_{4j+2}
+B_{4j+3}.
\]

Each input byte contributes an unsigned value from 0 through 255. Bytes with their high bit set are not sign-extended.

The interface contains no input-length argument independent of the block count. It cannot detect a short buffer or a trailing partial block.

### Preconditions and ownership

For ordinary supported use:

- The state must remain readable and writable throughout the call.
- The input must contain every block selected by the loop behavior below.
- Address advancement must remain valid for the complete processed region.
- Referenced global words must be readable.
- Concurrent unsynchronized modification of the state, input, or global words must not occur.

The function borrows both buffers. It does not allocate, free, retain, or transfer ownership of either buffer. It does not modify a caller-held pointer value.

Input and state overlap is not checked. Its consequences are described below; independent input and state storage is the straightforward usage contract.

## Behavior

### Block-count semantics

The block-processing body executes before the continuation condition is checked. Consequently, a zero count does **not** request a no-op.

Under signed arithmetic without overflow:

| Initial count | Blocks processed |
|---:|---:|
| Positive \(n\) | \(n\) |
| Zero | 1 |
| Negative, other than the minimum signed value | 1 |

After each block has been incorporated into the state, the local count is reduced by one. Processing continues only if that reduced count is positive.

The minimum signed 32-bit value requires special treatment because subtracting one is not representable as a signed 32-bit integer. Its exact behavior is **documented_only**; no portable execution result is promised for that argument.

For a positive count \(n\), the function consumes exactly \(64n\) bytes, assuming valid memory and successful completion. That byte total is a description of the accessed extent, not evidence that the function computes a checked size product.

### Initial state acquisition

Before processing input, the function loads the five state words into its working state. The supplied representation orders these initial reads as:

1. \(H_2\)
2. \(H_3\)
3. \(H_4\)
4. \(H_0\)
5. \(H_1\)

This ordering matters to a literal access trace or externally changing storage. It does not make concurrent mutation supported.

The initial working tuple is logically:

\[
(A,B,C,D,E)=(H_0,H_1,H_2,H_3,H_4).
\]

No initialization constants are substituted for caller-provided state.

### Message expansion

For each block, the sixteen decoded words are expanded into eighty logical message words. For indices 16 through 79:

\[
W_t=W_{t-3}\oplus W_{t-8}\oplus W_{t-14}\oplus W_{t-16}.
\]

There is **no rotation** of this XOR result. Substituting a message schedule that rotates each expanded word would change the behavior.

The eighty-word schedule is a mathematical description. It does not imply that the function allocates an eighty-word buffer or exposes intermediate words.

Input words are acquired in ascending word-index order. Their decoding is interleaved with early round calculations rather than performed as one separate up-front buffer copy. Every byte of the current block has been acquired before any state word is written for that block.

Within one four-byte decoding expression, a total order of individual byte reads is not established by the supplied representation.

### Round arithmetic

All state arithmetic is unsigned 32-bit arithmetic:

- Addition and subtraction wrap modulo \(2^{32}\).
- Right shifts of working words are logical.
- Rotations operate on exactly 32 bits.
- High bits discarded by left shifts or equivalent multiplication do not extend the result width.
- There is no saturation, signed-overflow error, or carry output for state arithmetic.

Let \(R_r(x)\) denote rotation of a 32-bit word left by \(r\) bits.

Each of the eighty rounds transforms the working tuple according to:

\[
T=R_5(A)+f_t(B,C,D)+E+W_t+K_t
\pmod {2^{32}},
\]

\[
(A',B',C',D',E')=(T,A,R_{30}(B),C,D).
\]

These equations specify the numerical transformation, not an instruction schedule or a set of observable memory stores.

The round-dependent Boolean functions and global contributions are:

| Round indices | Boolean function | Global contribution |
|---|---|---|
| 0–19 | \((B\land C)\lor(\neg B\land D)\) | Add \(G_0\) |
| 20–39 | \(B\oplus C\oplus D\) | Add \(G_1\) |
| 40–59 | \((B\land C)\lor(B\land D)\lor(C\land D)\) | Add \(G_2\) |
| 60–79 | \(B\oplus C\oplus D\) | Subtract \(G_3\) |

The complement in the first Boolean function is restricted to 32 bits.

Here \(G_0,G_1,G_2,G_3\) label four referenced global words. Their actual values are unavailable. In the final phase, the effective additive constant is:

\[
K_t=-G_3\pmod {2^{32}}.
\]

Replacing that subtraction with addition of the same numerical value would generally be incorrect.

The table’s use of one symbol per phase assumes each global remains stable during processing. The supplied representation references the appropriate global in every round expression; it does not explicitly take a single entry-time snapshot of all four values.

### Feed-forward and state publication

After eighty rounds, let the final working tuple be:

\[
(A_{80},B_{80},C_{80},D_{80},E_{80}).
\]

The function incorporates it into the state by componentwise modular addition:

\[
(H_0',H_1',H_2',H_3',H_4')
=
(H_0+A_{80},H_1+B_{80},H_2+C_{80},H_3+D_{80},H_4+E_{80})
\pmod {2^{32}}.
\]

Importantly, the state operands for this addition are reread from caller memory at the end of the block. They are not merely reused from the initial working-state loads.

The publication order is:

1. Read \(H_0\), add its round result, then write \(H_0'\).
2. Read \(H_1\), add its round result, then write \(H_1'\).
3. Read \(H_2\), add its round result, then write \(H_2'\).
4. Read \(H_3\), add its round result, then write \(H_3'\).
5. Read \(H_4\), add its round result, then write \(H_4'\).

These five writes are not an atomic state replacement. A failure partway through publication can leave only a prefix of the state updated.

If another block is processed, its initial working tuple is the newly computed five-word state. The input position advances by 64 bytes for each processed block.

## Side effects

### Writes

The function explicitly writes only the five state words, once each per processed block. It does not write an input buffer through the input pointer, and it does not explicitly modify the four global words.

If state storage overlaps input storage, a state write also changes bytes in the overlapping input region.

### Reads and overlap consequences

For each processed block:

- Exactly sixteen four-byte groups are decoded from its 64-byte input region.
- Expanded message words are derived internally rather than read from additional input.
- The five state words are reread during feed-forward.
- Global phase values contribute to the round calculations.

All current-block input reads precede that block’s state writes. Therefore, a state write cannot retroactively change message words already acquired for that block.

Overlap with a later block is different: state publication occurs before that later block is read. A later block can therefore contain bytes modified by an earlier block’s state update. The routine does not snapshot the entire input region at entry.

This establishes an access-order consequence, not a general portability guarantee for every possible typed-storage alias arrangement.

### Errors and external behavior

There are no explicit checks for null pointers, insufficient storage, invalid alignment, an inappropriate count, or overlapping buffers. There is no returned error code and no explicit recovery path.

Invalid memory can cause target-dependent failure. The function does not promise rollback, fault translation, or preservation of the original state after a failure.

No external function calls, allocation, deallocation, I/O, or callbacks appear in the supplied body. Temporary working material is not explicitly erased.

## Dependencies

No direct function dependencies are visible. There are therefore no additional opaque function IDs to enumerate.

The visible data dependencies are:

| Dependency | Role | Established status |
|---|---|---|
| Five-word state | Initial chaining value and mutable output | Caller-owned |
| Input blocks | Source of big-endian message words | Caller-owned, read through byte accesses |
| \(G_0\) | First-phase additive word | Value and mutability unknown |
| \(G_1\) | Second-phase additive word | Value and mutability unknown |
| \(G_2\) | Third-phase additive word | Value and mutability unknown |
| \(G_3\) | Final-phase subtractive word | Value and mutability unknown |

The target’s integer representation, pointer rules, native word layout, and memory-access behavior also affect execution. No assumption about an unknown callee preserving globals or releasing memory is needed: no such callee is visible.

## Acceptance examples

These are conditional acceptance criteria derived from static evidence. They are not executed tests.

### One-block transformation

Given valid independent state and input storage, stable global words, and a count of 1:

- Exactly the first 64 input bytes participate.
- The final state equals the specified eighty-round transformation followed by feed-forward.
- The input remains unchanged.
- Bytes outside the five state words are not explicitly written.

A numerical expected state requires the actual four global values.

### Big-endian decoding

If the first four input bytes are `01 23 45 67`, the first message word is \(0x01234567\), regardless of the native byte order used to store the state.

If those bytes are `80 00 00 FF`, the word is \(0x800000FF\), without byte sign extension.

### Expansion boundary

The first expanded word must satisfy:

\[
W_{16}=W_{13}\oplus W_8\oplus W_2\oplus W_0.
\]

For a block whose first sixteen decoded words are all zero, every expanded message word is zero. This does not imply that the resulting state is zero.

### Two-block chaining

Given stable globals, independent buffers, and a count of 2, a single call must produce the same final state as two consecutive count-1 calls using the first and second blocks respectively.

Both forms include feed-forward after the first block. Treating the two blocks as one uninterrupted 160-round operation without intermediate feed-forward is incorrect.

### Zero and negative counts

With valid storage for one block:

- Count 0 processes one block.
- Count \(-1\) processes one block.
- Neither leaves the state untouched merely because the count is nonpositive.

The minimum signed count is excluded from this example because of the decrement-overflow uncertainty.

### Width-sensitive behavior

Whenever a round sum or feed-forward sum exceeds \(0xFFFFFFFF\), only its low 32 bits are retained. An implementation that carries overflow into a wider persistent state does not satisfy the contract.

For the final phase, subtraction of \(G_3\) must be equivalent to addition of its 32-bit modular negation, not ordinary addition of \(G_3\).

### Aliased later input

If state storage overlaps bytes of the second input block, the count is 2, and execution is otherwise valid, the second block is decoded after the first block’s state writes. Acceptance must account for those modified bytes rather than assume an entry-time copy of both blocks.

## Uncertainties

- **documented_only — Global values:** The four global words’ contents are absent. Standard-algorithm constants must not be substituted without separate evidence.
- **documented_only — Global stability:** Their protection, initialization, and mutability are unknown. Fixed-constant results are conditional on stable values.
- **documented_only — Minimum signed count:** Decrementing the minimum 32-bit signed value exceeds the representable range. The supplied representation alone does not establish the executable’s result for this case.
- **documented_only — Instruction-level ordering:** Source-level access groups and state-publication order are visible. Exact instruction ordering, byte-read ordering within expressions, access atomicity, and fault timing are not established.
- **documented_only — Platform details:** Native state byte order, alignment enforcement, address-space limits, and precise invalid-access behavior are not supplied.
- **documented_only — Algorithm identity:** The structure supports a SHA-0-style interpretation, but does not establish standard conformance without global values and surrounding interface evidence.
- **documented_only — Caller guarantees:** No caller behavior is supplied to prove that counts are always positive, buffers never overlap, or state values use a particular initialization.

## Evidence

The contract is grounded solely in static examination of the supplied function body:

- Five unsigned working-state words are loaded before input processing.
- Input bytes are combined into sixteen big-endian words per 64-byte block.
- Expanded words use four-way XOR without a schedule rotation.
- Eighty round transformations form four twenty-round phases.
- Three phase contributions are added; the fourth is subtracted.
- Feed-forward rereads and writes the five state words in ascending component order.
- The count is decremented after processing, with continuation only while positive.
- No validation, external calls, allocation, padding, digest serialization, or explicit temporary erasure is visible.

No runtime tests have been performed. Numerical output vectors, target-level memory traces, and standard-algorithm conformance remain unverified.
