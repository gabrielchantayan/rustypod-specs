<!-- Trusted provenance: F-573b63bda7bf; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-573b63bda7bf

## Purpose

F-573b63bda7bf constructs or extends a byte-oriented output using table lookups, optional helper-based initialization, and recurrence over records spaced 16 bytes apart. It then invokes a common finalization dependency and returns a 32-bit zero on normal completion.

The visible structure resembles a table-encoded expansion algorithm: initialization produces one or more records, and later records combine table-transformed bytes with earlier output. That interpretation is **inferred intent**, not an established identification of an algorithm, cipher, or format.

The supplied material establishes memory-access structure and dependency order, but omits the values of numerous global words that control dispatch, addressing, arithmetic, and termination. Consequently, a complete numerical input-to-output specification is **documented_only**. In particular, conventional mode numbers, exact record counts, and ordinary bytewise exclusive-or semantics must not be assumed.

## Interface

The function accepts ten positional arguments.

| Position | Contract role |
|---|---|
| 1 | Source base address. Read directly during table-based initialization and passed to initialization dependencies. |
| 2 | Mode or dispatch word. Combined with global words to select an initialization and expansion family. |
| 3 | Extent or count word. Participates in loop-limit calculations and is passed unchanged to finalization. Its unit is not established. |
| 4 | Address of a flag word. Dereferenced near entry to select direct table-based initialization versus helper-based initialization. |
| 5 | Initialization-table base address. Direct initialization uses byte loads from banks spaced 256 bytes apart. |
| 6 | Opaque 32-bit helper argument. Forwarded to initialization dependencies without direct dereferencing by this function. |
| 7 | Expansion-table base address used by the general recurrence family. Banks are spaced 256 bytes apart. |
| 8 | Expansion-table base address used for the first byte of one specialized recurrence branch. Banks are spaced 256 bytes apart. |
| 9 | Shared substitution-table base address used by recurrence branches. |
| 10 | Output base address. Receives direct byte stores, is read as recurrence state, and is passed to dependencies. |

**Representation.** The supplied interface represents addresses, integer arguments, and the return value as 32-bit quantities. Direct data-table and output accesses are one byte wide; the flag access is one word wide. The target ABI, alignment requirements, and plain-character signedness are not independently supplied.

**Return value.** Every visible normal exit returns the 32-bit value zero. Dependency return values are not used. Zero is not evidence that the requested extent was valid, that a particular number of bytes was produced, or that a dependency succeeded internally.

**Caller obligations.**

- Argument 4 must permit the entry-time word read.
- Every source, table, and output address actually selected by the active path must be accessible with the required read or write permission.
- Output bytes used as recurrence inputs must already have been initialized by an earlier operation or supplied by the caller.
- Arguments must satisfy any additional requirements imposed by the dependencies.
- The caller must not infer safe capacities solely from argument 3. Exact accessed ranges also depend on omitted globals.

No ownership transfer is expressed by the direct body. Whether a dependency retains, releases, or otherwise manages an argument is unknown.

## Behavior

### Dispatch and flag interpretation

The function reads global control words, adjusts the mode word, and reads the flag word before selecting its main path. Mode selection consists of arithmetic and sign predicates involving the mode and global values; the supplied evidence does not establish their ordinary numerical interpretation.

The flag expression can be characterized more precisely. Under 32-bit modular evaluation, its negative result corresponds to an original flag value of zero. Therefore:

- **Zero flag:** initialization is performed through direct source-byte and table-byte accesses.
- **Nonzero flag:** initialization is delegated to one or more helper calls.

This includes nonzero flag values other than one. The function does not visibly write the flag word.

There are three structural path families:

1. **Independent-record initialization:** produces records directly from the source or through repeated helper calls, without the visible recurrence used by the other families.
2. **Two-seed specialized expansion:** initializes two output regions, then generates additional records using one of two related recurrence branches.
3. **General expansion:** initializes one output region, then generates additional records using a common recurrence.

These are descriptive names, not established mode names. The mapping from argument 2 to these families is **documented_only**.

### Direct initialization

Direct initialization reads a source byte, derives an index from that byte and global values, reads one initialization-table byte, and stores that byte to output.

The first byte-index preparation adds 226 and retains the low eight bits. This step is equivalent to subtracting 30 modulo 256. Further arithmetic determines the actual table address; the evidence does not justify treating that address as simply the original byte value.

Table-bank spacing is explicitly 256 bytes. Selection of a bank depends on a byte-position expression. That spacing does not independently establish that every resulting within-bank offset lies between zero and 255.

The path families differ in their direct initialization structure:

- **Independent-record family:** an outer loop selects source and destination record positions. An inner loop performs individual source-read, table-read, output-write operations. Source stride and initial positions depend on global words. Destination record spacing is 16 bytes.
- **Two-seed family:** each accepted loop iteration initializes a byte in one output region, then a corresponding byte in a second region displaced by 16 bytes. The first output store occurs before the second source byte is read.
- **General family:** one byte is initialized per accepted loop iteration, with source, table-bank, and destination positions derived from a shared position expression.

The loop tests occur before their bodies. A loop may perform no initialization writes if its initial termination predicate is already satisfied. Exact iteration counts are not established.

### Helper-based initialization

With a nonzero flag, the corresponding direct initialization is replaced as follows:

- **Independent-record family:** calls F-026d9bfbb983 repeatedly. Each call receives the original source base, a computed source displacement, argument 6, and a destination address at a globally adjusted 16-byte record position.
- **Two-seed family:** first calls F-d2332752ccd0 with arguments 1, 6, and 10. It then calls F-026d9bfbb983 with the original source base, a global displacement, argument 6, and output base plus 16.
- **General family:** calls F-d2332752ccd0 with arguments 1, 6, and 10.

Calls are ordered as described. The body does not inspect their return values before proceeding.

The arguments supplied to F-026d9bfbb983 include a displacement as a separate argument; the caller does not simply replace the source-base argument with an advanced pointer.

### Record expansion

Both recurrence families write output records with a 16-byte stride. For each accepted expansion iteration, stores within the new record occur in ascending byte order, from offset 0 through offset 15.

The first four bytes use substitution-table reads combined with earlier output bytes. The remaining twelve bytes combine earlier-record bytes with bytes already written in the current record.

For offsets 4 through 15, the current-record input is four positions earlier:

- Offset 4 consumes the newly written byte at offset 0.
- Offset 7 consumes the newly written byte at offset 3.
- Offset 8 consumes the newly written byte at offset 4.
- Offset 15 consumes the newly written byte at offset 11.

Thus the body establishes an in-place dependency chain. Producing all sixteen results solely from a snapshot taken before the record begins is not generally equivalent.

### General recurrence family

The first four output bytes consume an earlier record’s final four bytes in the order 13, 14, 15, 12. Each is also combined with the corresponding earlier-record byte at offset 0, 1, 2, or 3.

The first substituted byte uses argument 7, with a table bank selected by a record-position expression. The next three use argument 9.

Offsets 4 through 15 combine the corresponding earlier-record byte with the current-record byte four positions earlier. No direct substitution-table loads are visible for these twelve output positions.

The exact relationship between the earlier record, destination record, and iteration number depends on omitted globals. Describing the source unconditionally as “the immediately preceding record” would exceed the evidence.

### Two-seed specialized recurrence family

A global-dependent iteration predicate selects one of two branches.

**Rotated substitution branch:**

- Reads the reference record’s tail in the order 13, 14, 15, 12.
- Uses argument 8 for the substitution contributing to destination offset 0.
- Selects an argument-8 bank using a signed division by two of a computed position.
- Uses argument 9 for substitutions contributing to offsets 1 through 3.
- Combines those substitutions with offsets 0 through 3 from another globally positioned output record.

The signed division must not be replaced with unsigned division or an assumed floor operation. For negative odd dividends, truncation toward zero and flooring differ.

**Unrotated substitution branch:**

- Reads the reference record’s tail in the order 12, 13, 14, 15.
- Uses argument 9 for all four substitutions.
- Combines them with offsets 0 through 3 from another globally positioned output record.

Both branches then write offsets 4 through 15 using the four-byte current-record dependency described above. Their earlier-output base is computed separately from the tail-reference base. Equality between those bases is not established.

The iteration branch must not be labeled “odd/even,” “every fourth round,” or another conventional schedule without the missing global values.

### Byte arithmetic

Byte stores and assignments to byte-sized intermediates retain their low eight bits.

A common byte-normalization family has the mathematical effect

\[
N_c(x)=(x-1-c)\bmod 256.
\]

Here \(c\) is the additive constant used by that occurrence of the normalization. In particular, an occurrence using 64 produces \(x-65\) modulo 256. Other occurrences use global-derived constants and cannot automatically be treated as equivalent.

A common two-input combining family has the form

\[
B_{m,t}(a,b)=
\left(
a+b+
\big((m-2a)\mathbin{\mathrm{OR}}(m-2b)\big)
+t
\right)\bmod 256.
\]

The OR is bitwise. Many visible instances use 125 for \(m\) and −125 for \(t\); other instances depend on global values. This is not a basis for asserting that every combination implements the same decoded operation.

Loop control, pointer calculations, and table-address calculations use wider arithmetic. They must not be truncated to eight bits merely because their final memory access is byte-sized. Signed comparisons, signed shifts, unsigned intermediates, and 32-bit wraparound distinctions can affect path selection and addresses.

### Common completion

After the selected initialization or expansion path finishes, the function calls F-22d72f1ec54a with:

1. The original output base.
2. The original argument 3.
3. The literal value 8.

If that dependency returns normally, F-573b63bda7bf returns zero.

This call is reached even when the selected loops execute zero times, provided execution reaches completion normally. Its behavior is not established as padding, validation, conversion, or cleanup.

## Side effects

**Directly established:**

- Reads global control and arithmetic words at multiple points.
- Reads the flag word near entry.
- Reads selected source bytes and table bytes on direct paths.
- Reads output bytes as recurrence inputs.
- Writes individual output bytes.
- Calls the dependencies in the path-specific order above.
- Performs no visible allocation, release, or explicit global store.

There is no visible bounds check, null check, capacity check, status propagation, rollback, or error-reporting branch.

A failed memory access or nonreturning dependency can leave partial output. No transactional guarantee is established.

**Aliasing.** No non-aliasing contract is supplied. If output overlaps source, tables, or other accessed storage, earlier stores can affect later reads. Replacing ordered accesses with bulk copies or preloaded table snapshots is not justified for such inputs.

**Global state.** Some globals are sampled before dependencies; others are read afterward. Dependency behavior must not be assumed to preserve them. A reimplementation that snapshots all globals at entry could differ if a dependency changes later-read state.

**Dependency effects.** The visible body does not establish what dependencies read, write, retain, allocate, or release. In particular, finalization may alter output beyond the direct stores described here.

## Dependencies

| Opaque ID | Established invocation contract | Unknown behavior |
|---|---|---|
| F-d2332752ccd0 | Receives source base, argument 6, and output base on applicable nonzero-flag paths. | Access ranges, transformation, ownership, global effects, and failures. |
| F-026d9bfbb983 | Receives source base, computed displacement, argument 6, and a destination address. Called once or repeatedly according to the selected family. | Meaning of displacement, exact output size, ownership, global effects, and failures. |
| F-22d72f1ec54a | Called after normal path completion with output base, original argument 3, and 8. Return value ignored. | Final transformation, access extent, error behavior, ownership, and global effects. |

No dependency body is supplied. Their names here convey identity only.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Zero flag selects direct initialization.**  
   Given a readable flag word containing zero and valid memory for an accepted direct-initialization iteration, the observed sequence includes a source-byte read, an initialization-table-byte read, and the corresponding output-byte store. No initialization helper replaces that iteration.

2. **Nonzero flag selects helpers.**  
   Given a nonzero flag and dispatch into the two-seed family, F-d2332752ccd0 precedes F-026d9bfbb983. The latter receives output base plus 16. Both precede common finalization if they return normally.

3. **Ordered two-seed writes remain observable.**  
   Given direct two-seed initialization, the first output byte is stored before the second source byte for that iteration is read. If those addresses alias, the second read can observe the first store.

4. **Recurrence consumes fresh output.**  
   Given an accepted expansion iteration with valid nonoverlapping reference storage, the value contributing from current-record offset 0 to offset 4 is the value just generated for offset 0. Offset 8 subsequently consumes the newly generated offset 4.

5. **Tail ordering differs between specialized branches.**  
   Conditional on the rotated branch, the first-four-byte substitution inputs follow tail offsets 13, 14, 15, 12. Conditional on the unrotated branch, they follow 12, 13, 14, 15.

6. **Byte arithmetic wraps.**  
   An instance of \(N_{64}\) receiving byte value zero produces 191. It does not saturate at zero or report underflow.

7. **Empty loop bodies do not skip finalization.**  
   If all selected loop tests reject their first iteration and no earlier operation fails, F-22d72f1ec54a is still called with the original output base, original argument 3, and 8.

8. **Normal return is not dependency-status forwarding.**  
   If all invoked dependencies return normally, their return values do not replace the function’s final zero.

## Uncertainties

The following remain **documented_only**:

- Global values and their mutability.
- Numerical mode-to-family mapping.
- Exact loop bounds, initial record numbers, and output length.
- Source strides and helper displacement values.
- Exact table-index functions and required table capacities.
- Whether different global-derived byte operations are numerically equivalent.
- Target plain-character signedness and complete machine-arithmetic semantics.
- Valid argument-3 range and units.
- Dependency contracts, failure behavior, and ownership effects.
- Supported aliasing and concurrency conditions.
- Whether all intended inputs terminate.

An AES-like or other cryptographic interpretation is not part of this contract. Neither familiar record sizes nor familiar tail permutations establish algorithm identity.

## Evidence

This contract is based solely on static inspection of the supplied function representation and the supplied opaque dependency mapping.

Established evidence includes ten arguments, an entry-time flag read, three structural path families, 256-byte table-bank spacing, 16-byte output-record spacing, ordered byte stores, recurrence through newly written output, three external dependency identities, common finalization arguments, and a constant normal return.

The zero/nonzero flag classification and byte-normalization identity are algebraic deductions under the stated width assumptions. Algorithmic purpose is inferred; omitted constants and dependency behavior remain unknown.

No implementation access, runtime execution, or tests were performed.
