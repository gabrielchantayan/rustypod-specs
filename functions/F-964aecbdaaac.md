<!-- Trusted provenance: F-964aecbdaaac; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-964aecbdaaac

## Purpose

F-964aecbdaaac accepts five arguments and conditionally reads, transforms, compares, and writes memory under global-driven control. It also invokes two dependencies using caller-derived pointers and temporary storage, and can return an unsigned 32-bit result.

**No end-to-end success predicate is established.** The supplied representation exposes individual actions and their local ordering, but not the global values needed to determine their reachability or overall sequence. It does not establish a particular file format, cryptographic operation, authentication guarantee, or interpretation of the return value.

Structured-data processing and comparison are plausible inferred purposes. They are not acceptance guarantees.

## Interface

### Arguments

| Position | Visible representation | Established use |
|---|---|---|
| 1 | Pointer to unsigned 32-bit words | Retained for later binding to a working word-input pointer. Its leading word is read in arithmetic and comparison-related actions; another view starts four bytes later. |
| 2 | Byte pointer | Retained for later binding to an input role. That role is null-tested and supplied to F-8c3a59e8453d. |
| 3 | Signed 32-bit integer | Retained and multiplied by a global value during argument binding. No independent range check is established. |
| 4 | Byte pointer | Retained for later binding to a candidate byte-input role. It can subsequently become the active byte-input pointer. |
| 5 | Byte pointer | Bound to both a retained dependency-argument role and a possible destination role. The retained role is null-tested and supplied to F-3af4702f4ddf. |

These representations do not establish a complete ABI, universal buffer lengths, or universally optional arguments.

The working pointers are not all bound to arguments at entry. They initially include null values; a dispatcher action performs the argument binding. Therefore descriptions involving original arguments are conditional on that action having executed and the relevant role not having been rebound.

### Return value

The return is an unsigned 32-bit word. A private return accumulator starts at zero. One action replaces it with the product of a freshly read global scale and a working value. A separate action returns the accumulator.

Consequently:

- Returning before replacement yields zero.
- Returning after replacement yields the latest assigned 32-bit accumulator value.
- Zero is not established as a failure code.
- Boolean results, nonzero-success semantics, and a complete error-code set are unknown.
- Reaching a return action is not guaranteed.

### Memory and execution preconditions

Every executed access requires valid storage with the necessary extent, permissions, and target alignment. A four-byte load requires four readable bytes even when its result is immediately narrowed to one byte.

No sufficient universal length requirement can be recovered. Indexes and iteration counts depend on globals and working state. The existence of null tests does not prove that they precede every dereference or dependency invocation.

No non-aliasing requirement is explicit, but arbitrary overlap is not established as safe. Invalid-pointer behavior, exceptions, and dependency failures have no specified recovery contract.

## Behavior

### Dispatch and meaningful global-read boundaries

The initial control word is read once before the first dispatch evaluation. Later control values are assigned by actions rather than obtained by repeating that entry read.

Several recurring global roles must remain distinct:

- The **selector addend** participates in both the range check and switch selection.
- The **scale** participates in indexes, arithmetic, and sign-related calculations.
- The **multiplier** participates in arithmetic and counter updates.
- Other globals provide transition values, masks, offsets, and arithmetic factors.

Each range-check evaluation has a visible sequence:

1. Read and cache the multiplier.
2. Read and cache the scale.
3. Read the selector addend for the unsigned range check.

The checked selector is the control value plus that addend, interpreted as an unsigned 32-bit value. Values above 79 enter an internal recovery path. That path reads one global into working state, then another into the control state, and retries the range check.

After a range check succeeds, the routine reads the scale again and derives a signed-right-shift value by shifting it 30 positions. It then reads the selector addend again for switch selection.

The cached scale, the scale used for the signed shift, and subsequent scale reads are therefore separate observations. Likewise, the range-check addend and switch-selection addend are separate reads. A contract must not collapse them into one snapshot.

There are 80 explicitly represented actions, selected by values 0 through 79. If the selector addend changes between checking and selection, the earlier check does not establish that the later selector remains in range. No explicit default action is shown; the common post-switch state calculation remains visible, but its definedness on such an unmatched path is unresolved.

Many actions select their continuation using a pointer comparison, null test, or extracted sign-related value. Others directly install a global-derived continuation. The recovery path is not an established error return. Reachability, termination, and overall action order remain unknown without the global values.

### Argument binding and pointer roles

The argument-binding action:

- Binds the working word-input pointer to argument 1.
- Binds a retained input role to argument 2.
- Sets the temporary-buffer split offset to 16.
- Binds the candidate byte-input role to argument 4.
- Binds the retained dependency argument and a possible destination to argument 5.
- Derives a working value by multiplying argument 3 by a fresh multiplier read.

The split offset initially equals zero. A split of 16 is conditional on argument binding having occurred.

Other actions independently change the active byte input, working source, working destination, temporary aliases, and word-oriented comparison pointer. Those roles must not be treated as interchangeable.

### Observed layouts and reads

The following relationships are established when the corresponding setup actions execute with suitable prior bindings:

| Relationship | Visible use |
|---|---|
| Working word input, offset 0 | Four-byte unsigned reads for arithmetic and comparisons. |
| Working word input, offset 4 | Initial word-oriented comparison view. |
| Active byte input, offset 1 | One-byte read transformed for a comparison-related calculation. |
| Active byte input, offset 2 | Working source paired with values derived from the leading word. |
| Active byte input, offset 49 | Working source for processing involving a 16-byte temporary area. |
| Active byte input, offset 82 | Working source established after F-8c3a59e8453d returns normally. |

These are address relationships, not a complete record format. The offset-49 setup does not independently establish a 16-byte source field, and offset 82 does not establish a sufficient accepted input length.

The action establishing the offset-4 and offset-2 views reads the leading word twice: once for a multiplied working value, then again for another working value. The next-control global is read between those two input reads. These are not one guaranteed snapshot.

The header-related comparison action also contains two separate leading-word reads in different expressions.

Some comparison accesses calculate a byte displacement from the word-oriented comparison pointer, perform a four-byte load at that displaced address, and then retain only its low eight value bits. Being based on a word pointer does not make this displacement an implicit four-byte stride. Which addressed byte corresponds to the retained bits depends on target byte order.

### Byte writes and counter timing

The visible byte-write behaviors are:

- Copy a byte unchanged.
- Store \(151x \bmod 256\).
- Store \((195x+60)\bmod256\).
- Store the constant byte 236.

The two nontrivial transformations are not inverses of each other. Their composition, with multiplication by 151 applied after the affine transformation, is:

\[
151(195x+60)\bmod256=(5x+100)\bmod256.
\]

This follows because \(151\times195\bmod256=5\).

The write actions also expose meaningful ordering differences:

- Some calculate an index and update a working counter before reading and writing the corresponding byte.
- Other actions perform the byte write first and then update their counter.
- Some use an already retained index rather than calculating it in the write action.

Cached and fresh globals are mixed deliberately in the represented operations:

| Write-action form | Counter-update observations |
|---|---|
| Unchanged copy at a retained index | Write first; update using the range-check multiplier snapshot, a fresh scale, and a fresh step-related global. |
| Affine write at a retained index | Write first; update using the range-check multiplier snapshot and a fresh scale. |
| Multiplication-by-151 write at a freshly scaled index | Write first; update using both range-check snapshots and an already retained working value. |
| Constant-236 write | Write first; update using a fresh multiplier, the range-check scale snapshot, and a fresh step-related global. |
| Copy or multiplication-by-151 write at a scaled, step-adjusted index | Calculate the index using fresh globals, update a counter with a fresh multiplier, then perform the byte read/write. |
| Affine write at another freshly scaled index | Calculate the index and update a working counter with a fresh multiplier before the byte read/write. |

A next-control global is read after the write and associated counter operations in these actions.

Pointer-order comparisons choose between continuations in several places. They suggest overlap-aware traversal, but do not establish general memmove behavior, a complete traversal policy, or safety for every overlap.

### Comparison-related operations

Comparison actions transform bytes, combine derived values with globals, form differences, and extract sign-related information. Some obtain their input byte through the four-byte-load-and-narrow behavior described above.

The visible transformations alone do not establish equality testing, lexicographic ordering, comparison length, or which outcome represents acceptance. Masks and multipliers remain material to those questions.

No constant-time property is established. Data influences arithmetic and branch selection; complete timing behavior is unknown.

### Arithmetic widths and promotions

Unsigned 32-bit additions, subtractions, multiplications, complements, and bitwise operations retain their 32-bit semantics. Byte stores retain only eight bits. Explicit masks to 255 also retain eight bits.

The comparison transformations include casts through unsigned 8-bit, unsigned 16-bit, and signed 16-bit representations. The value reaching the signed 16-bit cast is still between 0 and 255. The ensuing multiplication is promoted to signed 32-bit arithmetic; it is not a signed-16-bit multiplication.

In particular:

- \(255\times151=38505\).
- \(255\times195=49725\).
- Neither product fits signed 16-bit range.
- Both fit signed 32-bit range.
- The affine comparison expression adds an unsigned 32-bit constant before its explicit eight-bit mask.
- Later multiplication by 39 of an already masked byte value also uses promoted arithmetic, not an implicit 16-bit product.

The byte-write forms use negative coefficients equivalent modulo 256 to 151 and 195. Their eight-bit destination truncation establishes the transformations above.

Signed shifts, signed interpretations of working words, and some signed arithmetic also occur. The representation does not settle every overflow, conversion, or pointer-arithmetic rule for a portable reimplementation. Unbounded arithmetic must not silently replace the visible widths.

## Side effects

### Caller memory

Byte writes can affect caller storage whenever the current destination points there, including storage selected from argument 5.

There is no visible direct word assignment through argument 1. That is not an immutability guarantee: arguments can alias, and dependencies may modify memory through supplied pointers.

No rollback is visible. Earlier writes are not shown being undone if subsequent processing reaches an unfavorable result.

### Globals and temporary storage

The routine visibly reads globals but does not directly write them. Dependencies are not established to preserve them. Later fresh reads must therefore remain distinct from pre-call reads and range-check snapshots.

Temporary storage consists of:

- One 32-byte byte workspace.
- One five-word workspace, totaling 20 bytes.
- Two separate 16-byte byte workspaces.

The temporary contents are not initialized at entry. Complete initialization before every later use is unproven. No clearing before return is visible.

### Ownership and lifetime

No allocation, deallocation, or explicit ownership transfer is visible in this routine.

Passing caller or temporary pointers to a dependency does not establish that dependency’s ownership rules. Pointer retention, release, asynchronous access, and mutation require independent contracts. In particular, retention of temporary addresses beyond this invocation would require lifetime guarantees not supplied here.

## Dependencies

### F-8c3a59e8453d

Its call action supplies:

1. The current retained input pointer.
2. The integer 82.
3. The active byte-input pointer.
4. The 20-byte word workspace.
5. The integer 32.

No returned value is visibly consumed.

After normal return, the routine establishes the working source at active byte input plus 82, selects the word workspace as the word-oriented comparison view, and then reads the next-control global.

The post-call source assignment is not a new binding to the candidate byte-input pointer. Those are different roles.

The numeric arguments 82 and 32 have unknown units and meanings. Supplying 32 alongside a 20-byte workspace is an unresolved capacity question, not proof of either safety or overflow. Argument direction, write extent, failure signaling, ownership, retention, and global effects are unknown.

### F-3af4702f4ddf

Before this call, the routine:

- Establishes an alias to the 32-byte workspace.
- Establishes an alias to the second 16-byte workspace.
- Replaces the candidate byte-input pointer with the 32-byte workspace plus the retained split offset.
- Rebinds the working destination to the start of the 32-byte workspace.

**It does not rebind the existing working source or word-oriented comparison pointer.** Those roles retain their previous bindings in this action.

The dependency receives:

1. The first 16-byte workspace.
2. The integer 16.
3. The retained dependency pointer originally bound from argument 5.
4. The second 16-byte workspace.
5. The split pointer into the 32-byte workspace.

The split pointer is at offset 16 only if the binding action established that offset.

After normal return, the signed 32-bit dependency result is multiplied by fresh reads of the multiplier and scale and retained for subsequent processing. The routine then separately reads the next-control global and copies the computed result into additional working roles. This calculation does not substitute the earlier range-check snapshots for those fresh factors.

The expression establishes post-call factor reads, but not a left-to-right order between independent operands within the multiplication expression.

The result is not established as a Boolean, length, or error code. No overall ordering between this call and F-8c3a59e8453d is proven.

## Acceptance examples

These are conditional acceptance observations, not executable end-to-end vectors. No runtime tests have been performed.

1. **Affine write:** If the relevant action reads byte 0 at a valid source index, it stores 60. Inputs 1 and 2 produce 255 and 194 respectively.

2. **Multiplication-only write:** Reading byte 2 produces 46. Reading byte 255 produces 105, consistent with promoted multiplication followed by eight-bit truncation.

3. **Composition:** Applying the affine transformation to byte 1 produces 255; applying multiplication by 151 to that result produces 105, not 1. An implementation treating the transformations as mutual inverses would fail this observation.

4. **Copy and constant write:** A valid plain-copy action reading 165 stores 165. A valid constant-write action stores 236 regardless of source contents. Neither example establishes subsequent traversal.

5. **Word-read boundary:** One readable byte at a comparison address is insufficient for an action that loads four bytes before narrowing.

6. **Cached versus fresh factors:** For the multiplication-by-151 write whose counter update uses both range-check snapshots, replacing either snapshot with a later fresh read does not preserve the visible read contract. Other write actions explicitly require a mixture of cached and fresh factors.

7. **Second dependency preparation:** If the working source and word-oriented comparison pointer have existing bindings before F-3af4702f4ddf’s call action, that action itself leaves those bindings unchanged while rebinding the destination and candidate byte input.

8. **Post-call result:** If F-3af4702f4ddf returns 5 and the post-call multiplier and scale reads yield 2 and 3, the retained product is 30. Earlier cached factors do not determine this product.

9. **Return accumulator:** Reaching the return action before any accumulator replacement returns zero. No particular caller input is proven to reach that path.

10. **Null argument:** A visible null test alone is insufficient to classify a null argument as accepted or rejected.

## Uncertainties

The following remain **documented_only**:

- Global values, stability, and any permitted external mutation model.
- Reachability, action ordering, termination, and complete error paths.
- Defined behavior if range checking and switch selection observe different selector addends.
- Input format, sufficient lengths, complete access extents, and overlap guarantees.
- Argument 3’s meaning and accepted range.
- Return-value success or failure semantics.
- Target byte order, alignment requirements, and some signed arithmetic and address semantics.
- Dependency mutation, ownership, retention, failure behavior, and global effects.
- Adequacy of the 20-byte workspace for its dependency invocation.
- Initialization of temporary contents before every use.
- Behavior after invalid accesses or abnormal dependency completion.

These unknowns do not erase established read boundaries, pointer-role distinctions, truncation points, or within-action ordering.

## Evidence

**Established static evidence:** the supplied routine representation supports the interface widths, initialization, dispatch structure, cached-versus-fresh global reads, pointer offsets and rebindings, byte transformations, four-byte reads followed by narrowing, temporary sizes, dependency argument shapes, post-call operations, and return-accumulator behavior described above.

**Inferred intent:** structured-data processing, comparison or validation, and overlap-aware traversal. These interpretations add no acceptance guarantees.

**Evidence limits:** global initializers, dependency implementations, target execution details, and runtime observations were not supplied. No runtime tests have been performed.
