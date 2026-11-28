<!-- Trusted provenance: F-b0a5f0d3bd59; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b0a5f0d3bd59

## Purpose

F-b0a5f0d3bd59 performs a stateful, table-driven byte transformation. Its visible behavior alternates between preparing a working block and emitting individual transformed bytes into a destination region.

Block preparation includes conditional input conversion, word-sized combination with a context object, optional repeated table processing, sixteen ordered byte stores to a staging region, and an update to retained block history. Byte emission applies another position-dependent lookup before storing one destination byte.

**Established static evidence:** the supplied representation contains one explicit return, whose 32-bit value is zero. Execution otherwise continues through an unconditional outer loop.

**Inferred intent:** the 16-byte spacing, four-word working state, repeated table banks, and retained history suggest a block-oriented transformation. They do not establish a particular cipher, mode, encoding, authentication property, or padding convention. None is part of this contract.

**Scope limitation:** the visible four-argument interface does not account for all state consumed by the body. Essential pointers, counters, selectors, constants, and register-carried values arrive without initialization in the supplied representation. Consequently, this is a partial behavioral contract with explicit `documented_only` boundaries, not a complete independently executable algorithm.

## Interface

### Explicit inputs and return

The visible interface has four 32-bit arguments:

| Argument | Visible interpretation |
|---|---|
| First | Signed integer used as an emission counter; replaced during block preparation. |
| Second | Signed integer participating in the initial dispatch decision; subsequently replaced by the negation of the emission counter. |
| Third | Unsigned word participating in the initial dispatch decision; subsequently recomputed from loop-control arithmetic. |
| Fourth | Unsigned word participating in the initial dispatch decision; subsequently recomputed from the emission counter. |

The initial dispatch also depends on an incoming control-related word not included among these arguments. It is therefore not determined by the four arguments alone.

The explicit return is a 32-bit zero. Its meaning—success, exhaustion, failure, or another status—is not established. No distinct error return is visible.

### Additional required execution state

The body consumes these conceptual resources:

- A mutable block-position counter.
- Values used by a termination predicate.
- Input and destination base addresses.
- A writable staging-region address.
- A context address containing word data and a control word at byte offset 244.
- Multiple byte-table and word-table base addresses.
- Three selector-bearing objects controlling input preparation, auxiliary preparation, and the optional staging helper.
- An auxiliary byte-source address.
- An opaque value forwarded to each dependency.
- Retained block history and other scratch storage.
- Incoming position values used as byte offsets, word indices, and table-bank indices.
- Numerous 32-bit data words used in address calculations and branch predicates.

Their full caller-facing layout and initialization protocol are `documented_only`.

### Position notation

For describing layout and store order, this contract assigns semantic position labels **A through P** to the sixteen incoming position values. These are labels, not established numeric offsets.

The following distinctions are essential:

- **A, E, F, G** identify the four byte offsets used for word access within block-like regions.
- **A, B, C, D** also identify four word-state indices, where indexing is scaled by four bytes.
- **A, B, C, D** select word-table banks spaced 1,024 bytes apart.
- All sixteen labels participate in byte selection or byte placement.

It is not established that A through P are distinct, ordered, nonnegative, or equal to the integers 0 through 15. A conventional contiguous 16-byte layout requires additional evidence.

### Preconditions

For a defined execution, every selected byte and four-byte access must address valid storage with permissions appropriate to the access. The same applies to addresses derived from counters, context values, table indices, and incoming position values.

Word access alignment, byte order, and overlapping-storage rules are not established. A compatible implementation must not assume that four-byte accesses are interchangeable with byte accesses.

No null-pointer, capacity, context-size, or table-extent validation is visible.

## Behavior

### Dispatch and termination

Each outer iteration selects either block preparation or single-byte emission using a signed-negative test over mixed arithmetic and bitwise operations.

The predicate depends on incoming state on the first iteration. At the end of each completed iteration, the function refreshes the emission-related control values from the current emission counter, using 32-bit arithmetic and bitwise combinations. Thus, initial entry state and later loop state are not interchangeable.

The exact dispatch predicate depends on unavailable data-word values. It must not be replaced by an assumed “counter reached sixteen” rule.

On the block-preparation path:

1. The block-position counter advances by 16.
2. A separate signed-negative termination predicate is evaluated.
3. If that predicate selects termination, the function returns zero before reading the input-preparation selector or performing that block’s preparation.

The counter advance precedes termination. Previous destination or staging writes are not rolled back. No explicit return occurs on the emission path.

### Preparing the input block

After passing the termination check, the function reads a selector word from the first selector-bearing object. The selector address uses A as a word index.

An arithmetic predicate selects one of two preparation mechanisms:

- **Local byte-table preparation:** a loop reads bytes from the input region at positions derived from the advanced block position and a local index. Each byte is reduced through an 8-bit adjustment and used in a position-dependent byte-table address. The selected table byte is stored in input scratch.
- **Dependency preparation:** F-026d9bfbb983 receives the input base, a derived position value, an opaque argument, and the input-scratch address.

The local loop’s start and termination depend on unavailable data words. Sixteen iterations are plausible intent, not an unconditional guarantee.

After either mechanism, four word-sized values are copied from input scratch to saved-input scratch, at offsets A, E, F, and G, in that order. These are four separate reads and writes, not an established atomic block copy.

### Context combination and optional repeated processing

The function next produces four working words. Each combines an input-scratch word with a context word using an arithmetic-and-bitwise transformation.

The context row address is based on:

- The context base.
- The context control word at byte offset 244.
- A row stride of 16 bytes.
- One of the word offsets A, E, F, or G.

The control word is visibly read for individual address calculations. It is not established that the function takes one immutable snapshot of it.

A further predicate involving that control word determines whether to perform the larger word-table stage.

When selected, the stage:

- Reads working-state bytes at specified positions.
- Adjusts each selected byte modulo 256.
- Performs four-byte reads through four table banks spaced 1,024 bytes apart.
- Combines lookup words into four word-state entries, in lane order A, B, C, D.
- Initializes a descending repetition counter from the context control word.
- Repeatedly combines the word state with context rows and performs another table stage while an opaque signed predicate permits it.
- Finishes by combining the resulting state with another context row to produce the four words used for staging-byte generation.

The number of repetitions is not established. The descending counter alone is insufficient to define an ordinary bounded round loop.

If this stage is not selected, the function proceeds directly from the initial four working words to staging-byte generation. Some word-state storage read later has no visible initialization on that route. Its incoming validity is therefore a precondition or an unresolved representation issue; zero initialization must not be invented.

### Staging-byte generation

The function performs sixteen byte stores to the staging region. Each store selects a working-state byte, applies an 8-bit adjustment, reads a byte through the staging lookup base, and writes an affine transformation of that lookup byte.

If the selected lookup byte has unsigned value \(t\), the stored byte has value:

\[
(111t + 95) \bmod 256.
\]

This stored-byte equation is unaffected by treating the loaded byte as signed rather than unsigned, because those interpretations differ by 256.

The source positions and destination-store order are:

| Store order | Working-state byte position | Staging destination position |
|---:|---|---|
| 1 | A | A |
| 2 | H | B |
| 3 | I | C |
| 4 | J | D |
| 5 | E | E |
| 6 | B | M |
| 7 | K | P |
| 8 | L | J |
| 9 | F | F |
| 10 | M | O |
| 11 | C | I |
| 12 | N | L |
| 13 | G | G |
| 14 | O | H |
| 15 | P | K |
| 16 | D | N |

This is a positional description, not proof of a bijective permutation: incoming positions could coincide.

The lookup address calculations depend on unavailable data words and are not all textually identical. The contract does not reduce them to one presumed substitution table indexed directly by the original state byte.

### Word-state and history processing

After the sixteen staging stores, the function updates the four word-state lanes by combining them with a context row selected using A and a 16-byte stride.

It then chooses between two additional word-combination sources:

- **New auxiliary scratch:** the function constructs auxiliary data from the auxiliary byte source, then combines four auxiliary words into the word state.
- **Retained history:** the function combines four words from retained-history storage into the word state.

The selection predicate depends on the current block position and unavailable data-word values. It is not established as a simple first-block test.

Auxiliary construction has two alternatives selected through the second selector-bearing object:

- A byte-table conversion using position-dependent tables spaced 256 bytes apart.
- Nested word-table processing followed by byte extraction.

The word-table alternative uses visible table-address strides of 2,048 bytes and 1,024 bytes. Its scratch records are addressed with an eight-byte stride and four-byte component offsets. These address strides do not establish complete allocation sizes.

These word-state updates occur **after** staging-byte generation. They must not be described as directly modifying the sixteen staging bytes already written.

### Optional staging helper and history replacement

The function reads a selector word from the third selector-bearing object. An equality condition, expressed through signed difference tests and depending on a data word, controls a call to F-d2332752ccd0.

When called, the helper receives:

1. The staging address.
2. An opaque argument.
3. The same staging address again.

The function therefore explicitly permits identical first and third argument addresses at this call site. It does not establish the dependency’s general overlap semantics.

After this optional call, the function copies four words from saved-input scratch into retained history, in offset order A, E, F, G.

Finally, it resets the emission counter to a data-word-derived value and selects the staging address as the source for subsequent byte emission.

### Single-byte emission

On the emission path, the function:

- Derives a destination offset from the current block position, the pre-increment emission counter, and data-word adjustments.
- Increments the emission counter.
- Reads one byte from the current emission source at a previously retained position.
- Adjusts that byte modulo 256.
- Reads a byte from a position-dependent output table whose position stride is 256 bytes.
- Stores that byte directly to the derived destination address.

The staging affine transformation is not repeated here.

The retained source position is refreshed at the end of the iteration from the updated emission counter. On initial entry, that retained position is additional incoming state rather than necessarily a value derived inside this function.

## Side effects

Visible effects include:

- Incremental writes to input, saved-input, working-state, auxiliary, and history scratch.
- Sixteen ordered staging-byte stores per completed preparation path.
- Optional dependency effects.
- One destination-byte store per emission iteration.
- Persistent changes to loop counters and control state.

There is no visible allocation, release, ownership transfer, output-length result, or destination terminator store.

Pointer use does not imply ownership. In particular, the dependency calls do not establish whether a callee retains, releases, or mutates any supplied region.

The function is not transactional. Termination or an invalid access can occur after earlier output writes. No cleanup, rollback, retry, or error translation is visible.

Aliasing matters. Later reads can observe earlier writes when supplied regions overlap. No blanket disjointness or overlap-safety guarantee is supported.

## Dependencies

| Opaque function ID | Established call behavior | Unknowns |
|---|---|---|
| F-026d9bfbb983 | Conditionally called during input preparation with an input address, derived position, opaque value, and scratch destination. No returned value is visibly consumed. | Scratch coverage, format, global changes, failure behavior, pointer retention, and ownership effects. |
| F-d2332752ccd0 | Conditionally called after staging stores and word-state processing. First and third arguments are the same staging address. No returned value is visibly consumed. | Transformation, write extent, global changes, failure behavior, pointer retention, and ownership effects. |

Neither dependency may be assumed to preserve global data words or memory subsequently reread by this function. Values already held in working state are distinct from later memory reads.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **Termination before preparation:** if dispatch selects preparation and the post-increment termination predicate selects termination, the block-position counter has advanced by 16 and the function returns zero. That iteration does not reach the input selector, staging stores, or dependencies.

2. **Local preparation alternative:** if the first selector predicate selects local conversion, F-026d9bfbb983 is not called on that preparation path. Only iterations admitted by the local loop predicate produce scratch bytes.

3. **Staging byte values:** if a particular staging lookup returns 0, 1, 2, or 255, that store writes respectively 95, 206, 61, or 240.

4. **Observable store order:** if staging positions A and B designate the same byte, the second staging store supersedes the first at that address. Further coincident positions can overwrite it again according to the table above.

5. **Helper ordering:** when the optional helper condition is met and the helper returns normally, it is called after the sixteen staging-byte stores and before retained history is replaced.

6. **Helper suppression:** when that condition is not met, the preparation path still performs the visible history copies and emission-state reset.

7. **History provenance:** assuming ordinary disjoint scratch storage and no dependency mutation of saved-input scratch, replacement history comes from saved input words, not from the newly emitted staging bytes.

8. **Emission:** if dispatch selects emission and the calculated output lookup returns byte 0xA7, that iteration writes 0xA7 to its calculated destination address. It does not apply the staging affine transformation to 0xA7.

9. **Partial output:** if earlier emission iterations wrote destination bytes and a later preparation iteration returns zero, no visible operation restores the previous destination contents.

## Uncertainties

The following remain `documented_only`:

- The complete calling convention and hidden-state layout.
- Actual data-word values and whether they can change.
- Numeric meanings of A through P.
- Exact dispatch, termination, selector, and repetition predicates.
- Exact table contents and complete lookup-address functions.
- Valid input lengths, output lengths, capacities, and block-count rules.
- Required initialization of scratch and retained history.
- Byte order and permitted word alignment.
- Dependency contracts, including global and ownership effects.
- Whether the supplied representation corresponds to a complete entry point.

One lookup in the repeated word-table stage consumes a value without a visible prior definition in the supplied body. Exact behavior on that path cannot be recovered by assuming a convenient zero or sign-derived value.

Arithmetic must be interpreted at the represented 32-bit width. Signed-negative tests concern the high bit of the resulting word, not unbounded mathematical negativity. Byte adjustments wrap modulo 256.

The nested auxiliary path contains a right-shift count masked to eight bits, not explicitly to five bits. Behavior for counts of 32 or more requires target instruction semantics; it must not be silently replaced with modulo-32 shifting.

## Evidence

This contract uses only the supplied static representation and dependency-ID mapping.

Direct evidence supports the 16-byte counter advance, sole zero return, byte and four-byte accesses, context control offset 244, stated address strides, staging-store order, affine byte output, dependency argument relationships, and history-copy ordering.

A block-transform interpretation is inferred intent. Exact algorithm identity, ordinary block sizes, conventional round counts, bounds safety, and dependency semantics are not established.

No runtime tests have been performed. No implementation, assembly, table contents, caller state, or dependency bodies were available for verification.
