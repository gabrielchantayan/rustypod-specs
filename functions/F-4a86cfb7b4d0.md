<!-- Trusted provenance: F-4a86cfb7b4d0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-4a86cfb7b4d0

## Purpose

F-4a86cfb7b4d0 performs a stateful, table-driven transformation. Its outer loop selects between preparing an intermediate block-shaped result and emitting one byte from the current emission buffer through a position-specific lookup table.

Block preparation includes input acquisition, preservation of acquired words, context-dependent word mixing, conditional table-processing rounds, sixteen ordered byte substitutions, auxiliary-state mixing, an optional dependency call, and replacement of retained state.

**Established static behavior:** the supplied representation has an indefinitely repeating outer loop and one explicit normal-return path. That path returns the 32-bit value zero.

**Inferred intent:** the position increment of 16, four-word operations, context-row stride of 16 bytes, and byte permutations suggest block-oriented processing. They do not establish an algorithm identity, cryptographic property, operating mode, padding convention, or ordinary buffer-processing interface.

**Contract boundary:** the four visible arguments do not supply all effective inputs. Execution also depends on incoming execution state, scratch contents, pointer-like values, offsets, and externally stored arithmetic words. Their initialization is not supplied. This contract therefore describes established behavior and its unresolved prerequisites, rather than claiming a complete independently executable transformation.

## Interface

### Visible arguments and return

| Element | Width and interpretation | Established role |
|---|---|---|
| First argument | Signed 32-bit integer | Initial byte-progress state. Incremented on emission and reset after block preparation. |
| Second argument | Signed 32-bit integer | Input to initial activity selection. Subsequently replaced by negated byte progress. |
| Third argument | Unsigned 32-bit integer | Input to activity selection. Updated before selection and reconstructed after each completed activity. |
| Fourth argument | Signed 32-bit integer | Input to initial activity selection. Subsequently reconstructed from 15 and an external arithmetic word. |
| Return value | 32 bits | Zero on the sole explicit normal-return path. |

The evidence does not identify these arguments as source address, destination address, length, and context. Those conventional meanings must not be assigned to them.

### Additional required state

The effective interface includes:

- A block-position accumulator.
- Source-byte and destination-byte bases.
- A context base containing a 32-bit selector at byte offset `0xF4`.
- Control-word array bases and their selection indices.
- An intermediate-buffer base and a current emission-buffer base.
- Byte-table and word-table bases.
- An auxiliary-input base.
- An independently stored current emission offset.
- Byte offsets, word indices, and other incoming arithmetic state.
- Scratch contents that may be read without an earlier defining write on the selected path.
- Two distinct 32-bit opaque dependency inputs:
  - **Acquisition token:** supplied as argument 3 to F-026d9bfbb983.
  - **In-place token:** supplied as argument 2 to F-d2332752ccd0.

The two tokens originate in different incoming storage slots. Their equality, relationship, pointer interpretation, and ownership significance are not established. Neither is a shared “second argument to both dependencies.” Argument 2 to F-026d9bfbb983 is instead a value derived from the advanced block position and an external arithmetic word.

### Access widths and layout conventions

The body distinguishes byte accesses from 32-bit word accesses. Address calculations include:

| Scale or offset | Established use |
|---|---|
| 4 bytes | Word-array indexing and byte-dependent word-table entries |
| 16 bytes | Context-row selection |
| 256 bytes | Position-specific byte-table selection |
| `0x400` bytes | Word-table bank selection |
| `0x800` bytes | Auxiliary word-table group selection |
| `0xF4` bytes | Context selector field |

These calculations establish addressing structure, not allocation sizes, valid ranges, or alignment.

For the substitution schedule, this contract assigns descriptive labels **A through P** to sixteen supplied byte offsets. These labels do not imply numeric values, increasing order, uniqueness, or a conventional range of 0–15.

The principal four-word accesses use byte offsets A, E, I, and M. Temporary word-array positions use separately scaled indices associated with A, F, K, and P. A byte offset and a word index are not interchangeable even where their incoming numeric representation is shared.

### Preconditions

Every address reached on the selected path must support the indicated access width. This includes control words, context words, lookup entries, scratch reads, dependency arguments, and output writes.

No visible validation establishes:

- Non-null addresses or adequate capacities.
- Valid offset and table-index ranges.
- Permitted overlap among buffers, context, tables, and scratch.
- Alignment or byte order.
- Initialized scratch contents on every reachable path.
- Bounded loop counts or eventual termination.

Invalid accesses and unmet initialization requirements are not converted into a documented error result.

## Behavior

### Activity selection and termination

Each outer iteration first combines the second and fourth visible arithmetic states into the third state. A signed-negative predicate then selects block preparation or byte emission. The predicate also depends on incoming execution state and external arithmetic words.

After a completed activity, selection state is reconstructed from byte progress. Reconstruction includes negation, subtraction involving an external word, subtraction from 15, and a bitwise mask containing `0xFFFFFFEF`.

The evidence does not justify replacing this control flow with “prepare a block whenever the byte index reaches 16.” Initial selection also depends on state that has not yet been reconstructed by the loop.

On entry to block preparation:

1. The block-position accumulator advances by 16.
2. A separate signed predicate determines whether to return zero.
3. Acquisition and transformation proceed only if that predicate permits continuation.

The terminating iteration therefore advances the position before returning, but performs none of that iteration’s subsequent acquisition, preservation, transformation, intermediate-byte production, or dependency calls. Earlier effects are not rolled back.

Byte emission has no direct normal-return path. Arbitrary incoming state is not guaranteed to terminate.

### Acquisition and preservation

A selected 32-bit control word chooses between direct table-based acquisition and acquisition through F-026d9bfbb983.

In direct acquisition, a controlled loop reads source bytes at addresses derived from the source base, advanced block position, running position, and external arithmetic words. Each byte is normalized by adding 254 and retaining its low eight bits. A position-specific byte-table lookup supplies the byte written into acquisition scratch.

The loop’s actual iteration count and selected address range depend on unresolved incoming values. A 16-byte bound must not be assumed solely from the surrounding block-shaped processing.

In dependency-based acquisition, F-026d9bfbb983 receives:

1. Source base.
2. Advanced block position combined with an external arithmetic word.
3. Acquisition token.
4. Acquisition-scratch address.

The caller does not inspect its return value. The call alone does not establish that the scratch destination becomes initialized or contains any particular number of bytes.

After either acquisition branch, four 32-bit transfers copy acquisition scratch into preservation scratch at A, E, I, and M, in that order. These are ordered read-and-write transfers, not an atomic snapshot.

### Initial context combination

The function constructs four working words from acquisition scratch and a selected context row. Working-word writes occur at A, E, I, and M, in that order.

The context selector is read at byte offset `0xF4`; its value participates in a row address with a 16-byte stride. The selector field is read separately for individual word operations. A model that caches it once for the entire operation would remove visible reads.

The combinations use 32-bit arithmetic, complements, shifts, and bitwise operations parameterized by external words. Their appearance does not establish that they are ordinary XOR operations or any named algorithmic primitive.

The individual operations are not a uniform snapshot of acquisition scratch and context. Prior writes can matter if relevant addresses overlap, and repeated selector reads must remain distinguishable where the memory model makes them observable.

### Conditional table-processing rounds

A further signed predicate derived from the context selector and external words controls additional word-table processing.

When selected, the function reads working bytes, applies low-eight-bit normalization, derives word-table addresses, and combines four contributions into each of four temporary words. Word-table banks are selected using `0x400`-byte spacing, with four-byte scaling for entries.

Observable table-read order is not uniformly interchangeable:

- The first result group reads its four contributions in contribution order.
- Some later result groups read their second contribution before their first.
- Intermediate results are committed between result groups.

A descending round state controls a possible repeated sequence of context-row combination and table processing. Its initial value and signed termination predicate depend on the context selector and external words. A fixed round count is not established.

The repeated sequence uses an arithmetic value in table-address calculation before a visible initial definition. Later assignments do not establish its value on the first potential use. The affected path remains dependent on unresolved incoming state.

When this conditional processing completes, a final context-row combination writes four working words. If the entire conditional section is skipped, those additional writes do not occur.

### Sixteen intermediate-byte substitutions

The function next performs sixteen byte substitutions into the intermediate buffer. Each operation reads one selected working byte, adds 254 modulo 256, derives a byte-table address using external arithmetic words, and writes a transformed table byte.

If the fetched table byte is \(t\), the stored byte is:

\[
(111t + 95) \bmod 256.
\]

The stored low eight bits are the same whether a fetched byte with its high bit set is promoted as signed or unsigned. This fact does not resolve the separate table-index arithmetic.

The ordered read/write pairings are:

| Operation | Working offset read | Intermediate offset written |
|---:|---|---|
| 1 | A | A |
| 2 | B | F |
| 3 | C | K |
| 4 | D | P |
| 5 | E | E |
| 6 | F | J |
| 7 | G | O |
| 8 | H | D |
| 9 | I | I |
| 10 | J | N |
| 11 | K | C |
| 12 | L | H |
| 13 | M | M |
| 14 | N | B |
| 15 | O | G |
| 16 | P | L |

These are sixteen operations, not proof that sixteen distinct bytes are written. Coincident offsets permit later writes to replace earlier ones. Overlap between the intermediate buffer and working storage can make an earlier write affect a later read.

The table-address expressions use external words and are not established as one common lookup mapping for every position.

### Auxiliary-state combination

After the sixteen intermediate-byte writes, another context-row combination updates the temporary word state.

A signed predicate involving block position and external arithmetic state then selects between newly constructed auxiliary scratch and retained-state scratch.

Fresh auxiliary construction has two control-selected alternatives:

- Position-specific byte-table substitution of auxiliary input.
- Nested word-table processing, in-place word combinations, and extraction of bytes into auxiliary scratch.

The nested alternative uses group spacing of `0x800` bytes and bank spacing of `0x400` bytes. Its loops and index ranges depend on external values.

Byte extraction includes a dynamically calculated unsigned-right-shift count whose expression is masked to eight bits. That mask permits values through 255; it does not establish a valid 0–31 shift range. Out-of-range behavior requires target execution semantics that are not supplied.

Four selected auxiliary words are combined into the temporary word state. The first three results are stored before the fourth result is committed.

This processing follows intermediate-byte production. It does not, by itself, establish a change to the bytes already written there. Any such connection requires relevant aliasing or dependency behavior.

If earlier conditional table processing was skipped, subsequent temporary-word reads may depend on preexisting scratch contents rather than values produced by that conditional section.

### Optional call and retained-state replacement

A selected control word and a signed predicate determine whether F-d2332752ccd0 is called with:

1. Intermediate-buffer base.
2. In-place token.
3. The same intermediate-buffer base.

The equal first and third arguments establish an in-place argument arrangement, not the dependency’s semantics. The in-place token is independent of the acquisition token; equality between them is neither required nor established.

After this optional call, four transfers replace retained-state words from preservation scratch at A, E, I, and M, in that order. The source is preserved acquisition data, not the final working words or auxiliary-combined temporary words.

Because these reads follow the call, any dependency effects on preservation scratch can affect the retained values. Without aliasing restrictions or a dependency contract, preservation scratch cannot be assumed unchanged.

The function then resets byte progress using an external arithmetic value and selects the intermediate buffer as the current emission buffer.

### Single-byte emission

An emission iteration calculates its destination position using the block position and old byte-progress value, then increments byte progress.

It reads one byte from the current emission buffer using the separately stored current emission offset. That byte is normalized by adding 254 modulo 256 and used in a position-specific byte-table lookup. The fetched table byte is written directly as one destination byte; the intermediate-production multiply-and-add is not applied here.

On initial entry, the current emission offset is incoming state. After either completed activity, it is reconstructed from updated byte progress and an external arithmetic word. Initial agreement between progress and emission offset must not be assumed.

No word-sized destination transfer, padding, trailing-byte initialization, or output-length return is shown.

## Side effects

Direct effects include writes to acquisition, preservation, working, temporary-word, auxiliary, and retained-state scratch; intermediate-buffer writes; individual destination-byte writes; and updates to loop-carried progress, position, and selection state.

The body contains no explicit allocation, deallocation, logging, resource-management operation, or error-reporting call. This absence does not constrain either dependency.

No ownership transfer is established for any supplied address or opaque token. A dependency may not be assumed to own, release, preserve, or exclusively access the passed storage.

Dependency effects on external words, tables, buffers, and scratch remain unresolved. Reads after a call must not be replaced with assumed pre-call values without an independent preservation guarantee.

There is no explicit error return, recovery path, or rollback. Zero is the observed normal-return value, not an established success or failure designation.

## Dependencies

| Function ID | Invocation condition | Arguments in order | Caller use of result |
|---|---|---|---|
| F-026d9bfbb983 | Dependency-based acquisition selected | Source base; derived advanced-position value; acquisition token; acquisition-scratch address | Return value ignored |
| F-d2332752ccd0 | Later control-word predicate permits call | Intermediate-buffer base; in-place token; intermediate-buffer base | Return value ignored |

The acquisition token and in-place token come from distinct incoming storage slots. Their values may happen to coincide, but the caller neither establishes nor checks that equality.

Dependency algorithms, token meanings, memory effects, ownership, failure behavior, and global-state preservation are **documented_only**. No explicit self-call is present.

## Acceptance examples

These are conditional static acceptance criteria. No runtime tests have been performed.

1. **Termination before acquisition.** Given selection of block preparation and a terminating second predicate, the position advances by 16 and the function returns 32-bit zero. No subsequent acquisition or transformation from that iteration occurs.

2. **Distinct dependency tokens.** Given acquisition token 7 and in-place token 9, with both calls reached and those incoming values unchanged, F-026d9bfbb983 receives 7 as argument 3; F-d2332752ccd0 receives 9 as argument 2. The former’s argument 2 remains its derived position value. No token-equality precondition applies.

3. **Ignored acquisition return.** Given a returning F-026d9bfbb983 call, the caller continues to preservation reads without branching on the dependency’s result. Valid acquired contents remain conditional on initialization and dependency behavior.

4. **Intermediate-byte arithmetic.** A fetched substitution-table byte of 0 produces 95; 1 produces 206; 255 produces 240. These results describe the stored byte, not the table-index calculation.

5. **Normalization boundary.** Input bytes 0, 1, and 2 normalize to 254, 255, and 0 respectively. The normalized value alone does not determine the final lookup address.

6. **Permutation.** With distinct valid offsets and no relevant overlap, operation 7 reads G and writes O; operation 15 reads O and writes G.

7. **Repeated destination offsets.** If B and F denote the same destination offset, later writes targeting that shared address replace earlier contents. Sixteen operations do not imply sixteen unique outputs.

8. **Emission position.** Given one emission iteration, its destination position uses pre-increment progress. The emission-buffer read uses the stored emission offset, which need not equal initial progress.

9. **In-place argument equality.** Whenever F-d2332752ccd0 is reached, arguments 1 and 3 are equal. Buffer contents after the call remain conditional on its behavior.

10. **Retained-state source.** After the optional call, retained-state transfers read preservation scratch. If permitted aliasing or dependency effects changed that scratch, the subsequently read values—not an assumed earlier snapshot—are transferred.

## Uncertainties

The following remain **documented_only**:

- Complete incoming-state initialization and calling convention.
- External arithmetic-word values, mutability, and relationships.
- Concrete interpretation and reachability of control predicates.
- Numeric offset assignments, uniqueness, and bounds.
- Lookup mappings, allocation extents, and alignment.
- Exact round counts and termination guarantees.
- Provenance of the value used before visible initialization.
- Initialized temporary contents when conditional processing is skipped.
- Target byte order and large-shift semantics.
- Dependency behavior, token meanings, and ownership rules.
- Any relationship between the two distinct opaque tokens.
- Aliasing restrictions, concurrent mutation, and special-memory semantics.
- Meaning of zero and identification with a known algorithm.

Arithmetic requires width-correct treatment of 32-bit bit patterns, with signed interpretation at signed comparisons and explicit low-eight-bit truncation for byte results. Signed and unsigned right shifts are not interchangeable. Unbounded integer arithmetic, host-language signed-overflow assumptions, and guessed external constants are not substitutes for the missing target details.

## Evidence

This contract is based solely on the supplied static representation. No implementation access, dependency inspection, runtime execution, tests, or traces were available.

Established evidence includes access widths and address scales; the position advance before termination testing; dependency conditions and argument positions; distinct incoming storage for the two opaque tokens; ignored dependency return values; ordered preservation and retained-state transfers; the sixteen substitution pairings; byte-result truncation; and the sole explicit zero return.

Block-oriented intent is an inference. Algorithm identity, conventional interface meanings, complete lookup behavior, dependency semantics, and a fully initialized executable state remain unresolved.
