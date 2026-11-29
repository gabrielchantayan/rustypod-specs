<!-- Trusted provenance: F-126ecae58c5e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-126ecae58c5e

## Purpose

F-126ecae58c5e coordinates descriptor-associated dependency calls, requests storage for a 284-byte object and additional buffers, conditionally transforms bytes, invokes two dependencies with selected pointers, and may publish the object through a caller-provided output slot.

**Established static evidence:** these actions are selected by a dispatcher whose initial state, transitions, and arithmetic depend on globals with unavailable contents. The representation establishes individual operations and their internal ordering, but not a complete execution path through them.

**Inferred intent:** construction of an object using an external data source, with allocation-like and cleanup-like dependencies. The object’s format, resource type, success convention, and ownership protocol are not established.

This contract distinguishes observable operations from their possible purpose. In particular, a pointer passed to a cleanup-like dependency is not necessarily an allocated buffer: its tracked argument can also retain the pointer read from the descriptor.

## Interface

### Arguments and return value

| Position | Representation | Established use |
|---|---|---|
| 1 | Unsigned 32-bit word | Saved at entry and later introduced into internal computation. |
| 2 | Signed 32-bit word | Saved at entry and subsequently multiplied by a global coefficient. |
| 3 | Pointer to writable 32-bit pointer storage, or null | Saved as a possible publication destination. Nullness is tested separately from publication. |
| 4 | Pointer to a word-oriented descriptor | Saved, passed to dependencies, and directly accessed at the offsets below. |
| 5 | Opaque 32-bit value | Saved and supplied as the fourth argument of one F-c20f8fd87397 call form. |
| 6 | Unsigned 32-bit word | Used in arithmetic and calls. Its invocation-local storage is passed by address to F-4c6691984003. |

Pointers and word storage are 32 bits in the supplied representation; bytes are eight bits. Modification through the address of argument 6 changes the function’s invocation-local value, not the caller’s original argument variable.

The return value is an unsigned 32-bit word. Its tracked storage starts at zero. A separate operation replaces it with a global coefficient multiplied by an intermediate word, and another operation returns it. Neither zero nor nonzero has an established success or error meaning.

### Descriptor layout

| Byte offset | Established access |
|---|---|
| 0x00 | Read as a pointer-valued word for dependency arguments and one retained cleanup argument. |
| 0x04 | Read as a 32-bit operand in branch arithmetic. |
| 0x08 | Read in two branch-arithmetic operations. |
| 0x10 | Read and scaled for F-4c6691984003. |
| 0x14 | Its address is passed to F-4c6691984003. |

The required accessible extent from offset 0x14 depends on that dependency’s unavailable contract. No field is established as a length, version, string, or handle.

### Preconditions and errors

Each reached memory access requires valid storage of the accessed width. Publication requires a writable four-byte output slot. Word-source transformations require four readable source bytes even though they produce only one byte. Object-field accesses require valid object storage, and computed addresses must remain within storage permitted by the relevant operation or dependency.

Descriptor and output-slot null tests exist, but unavailable transitions prevent proving that they guard every dereference. Comprehensive validation, checked arithmetic, failure-time output clearing, and a numeric error convention are not established.

## Behavior

### Dispatch and global observations

The dispatcher selects among 123 operations using an unsigned 32-bit state difference. An out-of-range difference causes another dispatch attempt using a global fallback state. Unknown global contents leave initial selection, reachability, overall sequencing, iteration counts, and termination unresolved.

For describing distinct global observations, this contract names six coefficient globals:

| Label | Established role |
|---|---|
| A | Frequent scaling coefficient and signed-shift operand. |
| B | Companion multiplier used with A. |
| C | Multiplier in object-field, index, and bound expressions. |
| D | Multiplier used with counts and selected object fields. |
| E | Multiplier in another group of result and index expressions. |
| F | Companion multiplier used with E. |

These labels identify distinct globals, not known numeric values.

Each dispatch attempt copies the current sixth argument, then reads F, E, D, C, B, and A into entry snapshots, in that represented order. It subsequently reads the state-base and fallback-state globals. An out-of-range attempt repeats these observations.

For an in-range selection, A is separately reread to derive a signed right-shift-by-31 value, and another dispatch coefficient is read before the selected operation begins. The separately derived sign value therefore need not reflect the same A observation as the entry snapshot.

Operation bodies use both retained snapshots and fresh reads. A normal dependency return does not itself refresh entry snapshots. A subsequent dispatch attempt does.

Two distinctions are particularly important:

- Following F-4c6691984003, its return is multiplied by a freshly read status coefficient. The resulting word is multiplied by the entry A snapshot. The accompanying shift/XOR expression rereads the status coefficient but still uses that retained A snapshot.
- In the paired F-ad39bb0614a5/F-b09db3398a5a operation, B is read after the first call and retained across the second. Another B read scales the first result before the second call. After the second call, retained B scales its result, while subsequent A-dependent calculations use fresh A reads.

Where only an expression is supplied, no additional operand-evaluation order is imposed. Unknown callees are not assumed to preserve globals.

### Descriptor preparation and preliminary calls

One operation selects argument 4 as the working descriptor, saves argument 5, selects argument 3 as the output destination, scales the saved second argument, and introduces the saved first argument into computation.

Another operation clears an internal dependency-output word, records output-slot nullness, computes an intermediate product, and tests descriptor nullness. Other operations read descriptor offsets 0x04 and 0x08 in branch expressions. Their constants do not establish ordinary range checks.

F-4c6691984003 receives:

1. The address of invocation-local argument 6.
2. Descriptor plus 0x14.
3. The address of an internal 32-bit output word.
4. The pointer read from descriptor offset 0x00.
5. The word at descriptor offset 0x10 multiplied by fresh A and B reads.

The offset-0x10 calculation precedes the offset-0x00 read. The dependency can modify the supplied local argument and output storage. Post-call processing observes the snapshot/fresh-read distinction described above.

F-5b6d8972f588 receives the working descriptor, a computed word, the current sixth argument, and a writable internal word address. Before calling it, the operation writes object offsets 0x04 and 0x10. Post-call result processing uses fresh global reads. The operation also retains the dispatch-entry copy of argument 6 for later computation; that copy is distinct from the mutable current argument.

### F-b09db3398a5a call forms

Six five-argument forms are visible. Each obtains its first argument by reading descriptor offset 0x00 at that call site.

In the table, **shared retained word** denotes the computed value common to the four literal-one forms. Other tracked words have no established semantic meaning.

| Form | Argument 2 | Argument 3 | Argument 4 | Argument 5 |
|---|---|---|---|---|
| Standalone literal-one A | 1 | Shared retained word | 0 | Fresh site-specific global |
| Standalone literal-one B | 1 | Shared retained word | 0 | Fresh site-specific global |
| Standalone literal-one C | 1 | Shared retained word | 0 | Fresh site-specific global |
| Paired-call form | 1 | Shared retained word | 0 | Fresh site-specific global |
| Computed-second A | Tracked computed word | Current argument 6 multiplied by a fresh coefficient | 0 | Fresh site-specific global |
| Computed-second B | Tracked word multiplied by fresh A | Another tracked word | 0 | Fresh site-specific global |

The six final-argument globals are distinct. Only computed-second A visibly derives its third argument from argument 6.

One standalone literal-one site uses fresh E and F in post-call processing; two use fresh A and B. Computed-second B instead combines the entry A snapshot, the separately derived pre-operation sign value, and fresh B.

### Paired calls and retained descriptor pointer

Assuming normal dependency returns, the paired operation has this established ordering:

1. Read descriptor offset 0x00 and save that pointer as the tracked argument for F-5e3309c9d083.
2. Call F-ad39bb0614a5 with that saved pointer, literal 1, a fresh site-specific global, an internal 32-bit output address, and the shared retained word.
3. Read B and retain it across the next call. Separately reread B to scale the first call’s result.
4. Reread descriptor offset 0x00.
5. Call F-b09db3398a5a with the newly read pointer, literal 1, the shared retained word, literal 0, and its site-specific global.
6. Scale the second result using B retained before that call. Process the first scaled result and additional expressions using fresh A reads, then form the control selection.

The second call precedes testing the first call’s result. A zero or otherwise unfavorable first result does not gate the second call within this operation.

The second descriptor read does **not** replace the tracked F-5e3309c9d083 argument. If the first dependency changes descriptor offset 0x00, the second dependency can receive the changed pointer while the cleanup-argument tracker still contains the original pointer. Mutation of the descriptor or pointed-to storage is distinct from replacement of that retained pointer value.

### Object and buffer storage

F-d33f6d597e5d is called with exactly 0x11C, or 284, for the primary object. Its returned pointer is tested for null. No whole-object initialization is shown.

| Object byte offset | Established access or destination |
|---|---|
| 0x00 | Store a scaled dependency-output word. |
| 0x04 | Store a global word. |
| 0x08 | Store zero or scaled F-3d0cbc9c0022 output; later read for classification. |
| 0x0C | Clear one byte only. |
| 0x10 | Store a scaled internal output word. |
| 0x14 | Store the first-buffer pointer or zero. |
| 0x18 | Store a scaled count or zero. |
| 0x1C | F-ce23c453e760 destination with literal 0x80. |
| 0xB4 | F-ce23c453e760 destination with literal 0x10; transformation destination. |
| 0xC4 | Clear a word, pass its address to a dependency, and read it arithmetically. |
| 0xC8 | F-ce23c453e760 destination with literal 0x32; transformation destination. |
| 0xFC | Clear a word, pass its address to a dependency, and read it arithmetically. |
| 0x100 | Store a secondary allocation result or zero. |
| 0x104 | Store a global-derived value or count-derived expression. |
| 0x118 | Store a zero word. |

Untouched bytes are not established as initialized.

One operation clears offsets 0x14, 0x18, 0x100, and 0x118, writes a global-derived value at 0x104, and then requests the first count-derived allocation. Its result is compared with an internal null pointer.

A separate request uses the same visible size-coefficient/count form. Its result is stored at 0x100 before the nullness-based transition. Both sizes are 32-bit products without visible checked multiplication. Counts and globals may differ between operations, so equal requested sizes are not guaranteed.

### Other dependency-driven processing

F-ce23c453e760 has four six-argument forms:

| Argument 1 | Argument 2 | Argument 4 | Argument 5 |
|---|---|---|---|
| 0 | 0x80 | 0 | Object + 0x1C |
| Address of object + 0xC4 | 0x10 | 1 | Object + 0xB4 |
| Address of object + 0xFC | 0x32 | 1 | Object + 0xC8 |
| Address of mutable count | Scaled count | 0 | First buffer |

Argument 3 is a freshly read descriptor-first pointer; argument 6 is a computed word. Results affect control selection.

If the literal second arguments denote byte extents, the object destinations end at 0x9B, 0xC3, and 0xF9 inclusive. This capacity interpretation is inferred, not guaranteed by an available dependency contract.

In the first-buffer form, after normal return and represented result calculations, the tracked F-5e3309c9d083 argument is assigned the first-buffer pointer before control returns to dispatch.

F-c20f8fd87397 has two five-argument forms: a computed word, scaled internal output, working descriptor, either saved argument 5 or zero, and another scaled output. Its pointer-valued result is tested by represented unsigned ordering that distinguishes null from nonnull. In the saved-argument-5 form, object offsets 0x18 and 0x14 are written after the call and before that transition.

F-e038a8b6ff42 receives a saved first-buffer pointer, an intermediate pointer, and a 16-byte stack-local region. Later transformations may read that region. Its permitted write extent and resulting contents are unknown.

### Transformations

Visible transformations include byte-source reads, four-byte source reads narrowed to a byte, and literal-byte stores.

The basic byte mapping is:

\[
T(x)=(65x+20)\bmod256.
\]

A composed form subsequently multiplies by −63 and subtracts 20. Its net eight-bit result is identity. This algebraic identity does not eliminate the source access or reduce a represented four-byte read to a one-byte requirement.

Literal-fill operations store 0xEC, not zero. No terminator is implied. Computed bounds, index progression, repetition counts, and overlap safety remain unresolved. Each represented source read precedes its corresponding destination store.

### Pointer selection, publication, and exit

The argument tracker used by F-5e3309c9d083 starts null and has two visible assignment sources:

| Assignment site | Retained value |
|---|---|
| First-buffer F-ce23c453e760 operation, after return and result processing | First-buffer pointer |
| Paired-call operation, before F-ad39bb0614a5 | Pointer read from descriptor offset 0x00 |

The paired operation’s subsequent descriptor reread leaves this tracker unchanged. A later execution of either assignment site can replace its value. Complete transitions are unavailable, so no particular assignment-to-cleanup path is established.

F-5e3309c9d083 receives the tracker’s current value. Its return value is unused. Null tolerance, retention, release, and ownership effects are unknown.

F-e40599e38246 separately receives a selected object-or-null pointer; its return value is also unused. The two argument trackers are distinct.

Publication sets an intermediate word to zero and writes the object pointer through argument 3. Publication is not itself a return operation. No explicit failure-time clearing of the caller’s slot is shown, and publication does not establish ownership transfer.

## Side effects

Directly represented effects include repeated global and descriptor reads, object and buffer writes, pointer-producing calls, dependency access to invocation-local words and stack storage, and possible output publication.

No direct global write is shown. Dependencies may nevertheless modify globals, descriptor storage, supplied destinations, or external resources.

Retained and fresh pointer values can diverge. In the paired operation, descriptor mutation by F-ad39bb0614a5 can change the pointer passed to F-b09db3398a5a without changing the retained argument for F-5e3309c9d083. Consequently, the latter dependency must not be described as receiving only buffer-associated storage.

No general safe-copy direction, non-overlap guarantee, complete failure cleanup, or release protocol follows from the visible operations.

## Dependencies

Only opaque function IDs identify dependencies. Their semantic contracts are unavailable.

| ID | Established boundary role |
|---|---|
| F-d33f6d597e5d | Returns pointers for the 284-byte and count-derived requests. Allocation is inferred intent. |
| F-5e3309c9d083 | Receives a tracked pointer initially null and assignable from the first-buffer pointer or the descriptor-first pointer captured before the paired calls. Return unused; release semantics unknown. |
| F-5b6d8972f588 | Receives descriptor, computed word, current sixth argument, and writable word address. |
| F-ad39bb0614a5 | First dependency in the paired operation; receives the descriptor pointer also retained for F-5e3309c9d083. |
| F-b09db3398a5a | Six five-argument forms described above. |
| F-c1e7c5407bf9 | Produces an eight-bit result from scaled internal output. |
| F-00a2c5647a4f | Produces an eight-bit result from scaled object offset 0x08, at two sites. |
| F-d43cfe3bcb88 | Produces an eight-bit result from another scaled internal output. |
| F-e038a8b6ff42 | Receives saved buffer, intermediate pointer, and stack-local destination. |
| F-e40599e38246 | Receives a selected object-or-null pointer. Return unused. |
| F-3d0cbc9c0022 | Receives writable word address, computed word, zero, and descriptor-first pointer. |
| F-4c6691984003 | Receives mutable argument and output addresses plus descriptor-associated arguments. |
| F-efda6d785d87 | Receives computed word, writable count address, and descriptor-first pointer. |
| F-c20f8fd87397 | Two pointer-producing five-argument forms. |
| F-ce23c453e760 | Four six-argument forms described above. |

Some eight-bit results are combined with their negation and interpreted through a signed-byte sign bit. At those sites the calculation distinguishes zero from nonzero without establishing either outcome’s semantic meaning.

No dependency is assumed to preserve globals, retain or release memory, or honor an inferred destination capacity.

## Acceptance examples

These are **conditional static examples**, not executed tests.

1. **Primary storage request:** if the object-request operation is reached, F-d33f6d597e5d receives 284 and its result is tested for null. The resulting status is undocumented.

2. **Partial initialization:** reaching the clear at object + 0x0C changes exactly that byte. The next three bytes are not cleared by that operation.

3. **Byte mapping:** a valid basic transformation reading 0x01 writes 0x55; one reading 0xFF writes 0xD3.

4. **Composed mapping:** a consumed byte of 0xA7 yields 0xA7. A word-source form still performs a four-byte source read.

5. **Snapshot despite mutation:** suppose entry A is 3, F-4c6691984003 returns 2 and changes current A to 5, and the subsequent status-coefficient read is 7. The initial scaled-result product is 42, not 70. Other terms depend on their separately represented reads.

6. **Second paired call still occurs:** if F-ad39bb0614a5 returns normally with zero, F-b09db3398a5a is still called before that first result is tested.

7. **Retained coefficient:** if paired-call B is retained as 3 and the second dependency changes current B to 11, the second result is initially scaled by 3.

8. **Divergent descriptor arguments:** suppose descriptor offset 0x00 contains pointer P when the paired operation begins. P is retained for F-5e3309c9d083 and passed to F-ad39bb0614a5. If that call replaces the descriptor field with Q, F-b09db3398a5a receives Q while the cleanup-argument tracker remains P. If cleanup is subsequently reached without another tracker assignment, F-5e3309c9d083 receives P. This does not establish that such a path is reachable or that P is released.

9. **First-buffer assignment:** after the first-buffer F-ce23c453e760 operation returns and completes its result processing, its first-buffer pointer becomes the tracked F-5e3309c9d083 argument. That assignment does not establish ownership or eventual cleanup.

10. **Publication:** reaching publication with valid output storage writes the object pointer. Immediate return, a particular status, and ownership transfer are not implied.

## Uncertainties

The following remain **documented_only**:

- Global contents, complete transitions, reachability, and termination.
- Supported input ranges, complete validation order, and numeric status meanings.
- Exact count-derived request sizes, computed index bounds, and repetition counts.
- Descriptor semantics, external data format, and resource type.
- Dependency mutation, retention, write-extent, and release contracts.
- Whether either assignment to the F-5e3309c9d083 argument reaches a later invocation of that dependency on any particular execution.
- Ownership of the first buffer, descriptor-first pointer, intermediate pointers, and published object.
- Complete failure cleanup and failure-time output-slot contents.
- Alignment requirements, invalid-access consequences, and overlap behavior.
- Initialization and meaning of untouched object bytes.

Unsigned word calculations retain 32 bits where represented; byte stores retain eight bits. Signed shifts and signed-byte interpretations affect selection. The supplied representation does not establish portable signed-overflow behavior or a general cross-object pointer-ordering contract.

These unknowns do not erase established within-operation ordering, pointer assignments, or distinctions between retained values and fresh reads.

## Evidence

This contract derives from the supplied static representation and opaque dependency mapping. The earlier document and reviewer feedback are not independent behavioral evidence.

Established evidence includes argument widths, constants, offsets, access widths, dependency call forms, explicit global observations, local ordering, retained values across calls, and byte arithmetic.

For F-5e3309c9d083 specifically, the representation establishes null initialization of its argument tracker, assignment from the first-buffer pointer, assignment from the descriptor-first pointer before the paired calls, and preservation of that retained value across the subsequent descriptor reread.

Construction, allocation, classification, and cleanup are intent inferences. Missing global contents prevent a complete execution model, not specification of these visible operations.

No runtime tests have been performed.
