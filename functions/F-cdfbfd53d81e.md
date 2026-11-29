<!-- Trusted provenance: F-cdfbfd53d81e; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cdfbfd53d81e

## Purpose

F-cdfbfd53d81e initializes a caller-supplied destination, obtains two resource results, performs short-circuit validation, constructs wrappers and a selector-dependent object graph, and passes a final object to a submission dependency.

The normal return is the 32-bit word 1. The only explicit failure return is the 32-bit word 0, reached during resource validation. Construction is not transactional: initialization, size requests, dependency calls, and destination writes occur before validation finishes, with no explicit rollback.

**Inferred intent:** paired resources and selector-dependent graphs suggest transition or effect construction. That interpretation does not establish resource formats, timing units, interpolation rules, color encoding, or fixed-point semantics.

## Interface

### Arguments and result

The visible interface contains four 32-bit arguments:

| Position | Meaning |
|---|---|
| First | Address of a mutable destination object. |
| Second | Selector word. Values 0–24 have explicit cases; all other bit patterns use the default construction. |
| Third | First opaque input to F-418cc7cf316c. |
| Fourth | Second opaque input to F-418cc7cf316c. |

Return 1 means execution reached the end, not that construction or submission independently reported success. Return 0 denotes an explicit validation failure. Invalid memory, abnormal dependency termination, and other exceptional behavior are not translated into an established error result.

### Destination layout

Offsets below are byte offsets. Each direct field access is four bytes wide.

| Offset | Directly stored content |
|---|---|
| `0xB8` | Original selector, during finalization only. |
| `0xBC` | Word extracted from final-object offset 4. |
| `0xC0`, `0xC4` | First and second wrapper results. |
| `0xC8`, `0xCC` | First and second acquisition results. |
| `0xE0`–`0x108` | Selector-dependent scalar results in four-byte slots. |
| `0x10C`–`0x118` | Selector-dependent combination results. |
| `0x11C` | Initial base result. |
| `0x120`, `0x124` | Additional base results on selected paths. |
| `0x128`, `0x12C`, `0x130` | Transformed-base results on selected paths. |
| `0x134` | Aggregate result for selectors 5 and 23. |

Storage supporting every selector must permit direct accesses through byte `0x137`. Dependencies may impose additional storage or object invariants. Fields not written on a selected path are not explicitly cleared.

### Preconditions

Normal completion requires accessible destination storage and valid dependency interfaces, including:

- Each F-418cc7cf316c result must support an indirect operation selected through its interface-table entry at byte offset `0x10`; no preceding null check protects that operation.
- Receivers subsequently used through interface-table offset `0x44` must support that operation.
- Selected base results must permit a four-byte read at offset `0x1C`.
- The final construction result must permit a four-byte read at offset 4.
- All required dependencies must return normally.

No ownership, reference-counting, allocation-success, or null-tolerance convention is established.

## Behavior

### Initialization and acquisition

Initial setup calls F-0833507dd855 without explicit arguments, followed by F-979606fd565e with the destination and an unresolved static word designated **K-initializer**. The static-word read occurs after F-0833507dd855 and before its use by F-979606fd565e; it is not an established entry-time snapshot.

The initial base construction requests `0x34` bytes from F-8157a180d901, obtains an origin word from F-380d68353221, and passes those results to F-dff2a180229b with arguments `500, 0, 0, 0`. The construction result is written at `0x11C`.

For each opaque resource input, in argument order:

- F-418cc7cf316c resolves an intermediate receiver.
- Its interface operation at `0x10` receives that receiver and three zero arguments.
- The operation’s result is written at `0xC8` for the first input or `0xCC` for the second.

Both acquisition sequences finish before initial zero validation.

### Validation: cached results versus fresh reads

After the entire second acquisition sequence and the write at `0xCC`, the function rereads `0xC8`. This reread, **not the first acquisition’s cached original result**, supplies the first zero-check operand and, if validation proceeds, the first validation receiver.

The second zero-check operand is the **cached return from the second acquisition’s `0x10` operation**. The function does not reread `0xCC` for this initial zero check.

Consequently:

- A zero first acquisition result does not by itself guarantee return 0: calls during the second acquisition can change `0xC8` before its reread.
- A nonzero first acquisition result does not guarantee that the reread is nonzero.
- A zero cached second acquisition result causes return 0 even if accessible state at `0xCC` has changed.

If either checked operand is zero, validation returns 0 without a `0x44` operation. Otherwise, the first validation operation uses the receiver already obtained from the `0xC8` reread and receives a pointer to a four-byte temporary output area. A zero return causes immediate return 0.

Only after that operation succeeds is the second validation receiver reread from `0xCC`. There is **no additional null check** on this receiver. Its `0x44` operation receives a separate four-byte temporary output area; a zero return causes return 0. If an intervening dependency has made `0xCC` invalid, the earlier cached-result check does not protect this call.

### Wrappers

After both validations succeed, the function rereads `0xC8` and invokes its `0x44` operation again, using the first temporary area. The operation’s return word—not the temporary’s contents—is passed to F-798fb9f4fe09 as the sixth argument:

`3, 240, 320, 320, 2, operation-return-word, 0, 0, 0`.

The wrapper result is written at `0xC0`. The corresponding sequence then rereads `0xCC`, repeats its `0x44` operation with the second temporary area, constructs another wrapper with the same argument pattern, and writes `0xC4`.

Neither repeated operation’s return is checked before wrapper construction. Successful validation therefore does not establish a nonzero wrapper argument. These are repeated operations for the two resource positions; dependency side effects may cause their receiver identities to differ from the validation receivers.

### Construction conventions and read timing

The selector descriptions use these structural terms:

| Term | Established construction |
|---|---|
| Scalar | Request `0x18`; call F-545766d274bf with the request result and a scalar word. |
| Combination | Request `0x24`; call F-2b6fe108bb2f with the request result, a base word, and two scalar words. |
| Base | Request `0x34`; call F-dff2a180229b with the request result, an origin, a duration-like word, and three zeros. |
| Transformed base | Request `0x20`; call F-94cce93f71d7 or F-bdf1f57d9419 with the request result, a base word, and a scalar word. |

Each destination receives the construction dependency’s result, not necessarily the size-request result. No construction result is explicitly checked.

References to destination fields in construction arguments mean reads at the use site, after the associated size request. They are not guaranteed to recover previously stored results: intervening dependencies may modify the fields.

Four additional unresolved static words are designated **K-endpoint**, **K-middle**, **K-third**, and **K-duration**. Their reads have specific boundaries:

| Word | Established read timing |
|---|---|
| K-endpoint | Selectors 18/19: after the second scalar’s `0x18` request, before F-545766d274bf consumes it. |
| K-middle | Selector 22: after the `0x18` request for the scalar stored at `0xEC`. |
| K-third | Selector 22: after the `0x18` request for the scalar stored at `0xF8`. |
| K-duration | Selector 24: after the second additional base’s `0x34` request, before F-dff2a180229b consumes it. |

These names identify static-word use sites, not immutable values. In particular, a size-request dependency may change the word subsequently read. The representation does not establish the relative evaluation order of separate argument reads within one call.

### Single-combination selectors

Each path constructs scalars at `0xE0`, then `0xE4`, followed by a combination at `0x10C` using the base reread from `0x11C`. Final construction receives the size-request result, wrappers reread from `0xC0` and `0xC4`, and the combination reread from `0x10C`, followed by any extra argument shown.

| Selector | Scalar at `0xE0` | Scalar at `0xE4` | Final size | Final dependency | Extra |
|---|---:|---:|---:|---|---:|
| 0 | `0x00FF0000` | `0x00FF0000` | `0x58` | F-7dab40655d0e | None |
| 1, 15 | 0 | `0x01400000` | `0x60` | F-9b1b86efcc27 | None |
| 3 | 0 | `0x00A00000` | `0x60` | F-f2791b613f29 | None |
| 16, 17 | `0x01400000` | 0 | `0x58` | F-93e7aea8e35b | 0 |
| 18, 19 | 0 | K-endpoint | `0x58` | F-93e7aea8e35b | 1 |
| 2, 4, 6–14; outside 0–24 | `0x00FF0000` | 0 | `0x58` | F-7dab40655d0e | None |

Default construction does not normalize the selector. Finalization retains the original word.

### Selector 20

The following groups are completed in table order. Within each group, scalars are constructed in listed order, then the transformed base, then the combination.

| Combination | Scalar destinations and words | Transformed base |
|---|---|---|
| `0x10C` | `0xE0`: `0x00500000`; `0xE4`: `0x01400000`; `0xE8`: `0x00010000` | F-94cce93f71d7 uses `0x11C`, `0xE8`; stores `0x128`. |
| `0x110` | `0xEC`: `0x003C0000`; `0xF0`: `0x00F00000`; `0xF4`: `0x00010000` | F-bdf1f57d9419 uses `0x11C`, `0xF4`; stores `0x130`. |
| `0x114` | `0xF8`: `0x00FF0000`; `0xFC`: 0; `0x100`: `0x00040000` | F-94cce93f71d7 uses `0x11C`, `0x100`; stores `0x12C`. |

Each combination uses the transformed-base field and the first two scalar fields in its row.

After requesting `0x68`, F-5ff87ac1c249 receives the request result, both wrapper fields, combinations `0x10C`, `0x110`, `0x114`, and zero.

### Selector 21

Two combinations use the base field `0x11C`:

- Scalars `0x00500000`, `0x01400000` at `0xE0`, `0xE4`; combination at `0x10C`.
- Then scalars `0x00FF0000`, 0 at `0xE8`, `0xEC`; combination at `0x110`.

After requesting `0x60`, F-0305f0c7a32e receives the request result, both wrappers, combinations `0x10C`, `0x110`, and zero.

### Selector 22

Construction groups occur in this order:

| Combination | Scalar destinations and words | Base used |
|---|---|---|
| `0x10C` | `0xE0`: `0x00500000`; `0xE4`: `0x01400000`; `0xE8`: `0x00020000` | F-bdf1f57d9419 transforms `0x11C` using `0xE8`, storing `0x130`. |
| `0x110` | `0xEC`: K-middle; `0xF0`: `0x00A00000`; `0xF4`: `0x00030000` | F-94cce93f71d7 transforms `0x11C` using `0xF4`, storing `0x128`. |
| `0x114` | `0xF8`: K-third; `0xFC`: `0x00780000` | Rereads `0x128`; no new transformation. |
| `0x118` | `0x100`: `0x00FF0000`; `0x104`: 0; `0x108`: `0x00050000` | F-94cce93f71d7 transforms `0x11C` using `0x108`, storing `0x12C`. |

Within each row, scalars precede any transformation, which precedes the combination. Combinations use the first two listed scalars. K-middle and K-third are read after their respective size requests, not together at selector entry.

After requesting `0x70`, F-72a7e1db1cf3 receives the request result, both wrappers, combinations in the significant order **`0x10C`, `0x118`, `0x110`, `0x114`**, and zero.

### Selectors 5 and 23

These paths share construction but pass different final explicit words: 0 for selector 5 and `0x00FFFFFF` for selector 23.

Scalars `0x00FF0000` and 0 are constructed at `0xE0` and `0xE4`. Two additional bases follow:

| Destination | Origin | Duration-like word |
|---|---|---:|
| `0x120` | Fresh read through `0x11C` at base offset `0x1C`, plus 50 | 200 |
| `0x124` | Another fresh read through `0x11C` at base offset `0x1C`, plus 250 | 200 |

Each origin read occurs after its own `0x34` request. The additions concern 32-bit integer operands. No widened arithmetic, saturation, or defined signed-overflow behavior is established.

A combination at `0x10C` uses `0x120`, `0xE0`, `0xE4`. The combination at `0x110` uses `0x124` and the **reversed scalar order**, `0xE4`, `0xE0`.

Two temporary arrays are prepared before the subsequent `0x28` request:

- Two contiguous four-byte duration entries: 250, 250.
- Two contiguous four-byte object entries: reads from `0x10C`, then `0x110`.

F-f13aa1869bea is called after that request with no visible explicit arguments; its result is stored at `0x134`. The request result is not visibly passed to it.

F-8acbfc8a8dc9 receives that aggregate result, a fresh base-offset-`0x1C` read through `0x11C`, count 2, the duration-array address, and the object-array address.

After requesting `0x5C`, F-34032e5d8896 receives the request result, both wrappers, a reread of `0x134`, and the selector-dependent final word.

### Selector 24

Construction proceeds as two groups:

- Scalars `0x01400000`, `0x00A00000` at `0xE0`, `0xE4`; a base at `0x120` with origin reread through `0x11C` at offset `0x1C` and duration-like word 250; their combination at `0x10C`.
- Scalars `0x00FF0000`, 0 at `0xE8`, `0xEC`; a base at `0x124` with a fresh origin read and K-duration; their combination at `0x110`.

Both origin reads occur after the corresponding `0x34` request. K-duration is also read after the second request, not captured before it.

After requesting `0x60`, F-0cbaaa96ae57 receives the request result, both wrappers, combinations `0x10C`, `0x110`, and 1.

### Finalization

Every construction path converges on the same observable ordering:

- Read the four-byte word at offset 4 of the final construction result.
- Store the original selector at destination `0xB8`.
- Store the already-read word at `0xBC`.
- Call F-7a89f2f7fd9a without explicit arguments.
- Pass its result and the final construction result to F-4b539170a43a.
- Return 1, ignoring the submission dependency’s result.

There is no final-result null check. The extracted word is read before either destination write; final dependencies can subsequently modify accessible state.

## Side effects

Destination writes are progressive. Replaced values are not explicitly released, and partial state is not restored.

Before an explicit return 0, direct writes at `0x11C`, `0xC8`, and `0xCC` have occurred. Their values need not remain unchanged because dependencies may modify accessible state. This function has not yet constructed wrappers or selector-specific objects.

F-8157a180d901 receives size-like arguments, but its allocation, alignment, failure, and ownership semantics remain unknown. No explicit release operation appears.

The interface-output areas and selector-5/23 arrays have local lifetime. Their addresses are exposed to dependencies; copying, borrowing, or retention behavior is unknown.

No thread-safety, reentrancy, global-preservation, or destination-field-preservation guarantee is established.

## Dependencies

Opaque dependency IDs identify visible call relationships, not independent semantic contracts.

| Usage | Dependencies |
|---|---|
| Setup | F-0833507dd855; F-979606fd565e |
| Size requests and initial origin | F-8157a180d901; F-380d68353221 |
| Resource resolution and wrappers | F-418cc7cf316c; F-798fb9f4fe09 |
| Scalars, bases, combinations | F-545766d274bf; F-dff2a180229b; F-2b6fe108bb2f |
| Transformations | F-94cce93f71d7; F-bdf1f57d9419 |
| Single-combination final objects | F-7dab40655d0e; F-9b1b86efcc27; F-f2791b613f29; F-93e7aea8e35b |
| Multiple-combination final objects | F-5ff87ac1c249; F-0305f0c7a32e; F-72a7e1db1cf3; F-0cbaaa96ae57 |
| Aggregation | F-f13aa1869bea; F-8acbfc8a8dc9; F-34032e5d8896 |
| Submission | F-7a89f2f7fd9a; F-4b539170a43a |

Indirect operations have no supplied opaque IDs. Interface offsets `0x10` and `0x44`, receivers, and visible arguments identify their usage only.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests.

1. **First checked word is zero.** If the post-second-acquisition reread of `0xC8` is zero, return is 0 without a `0x44` operation. Both acquisitions have already occurred. The first acquisition’s original result alone does not decide this outcome.

2. **An originally zero first result changes.** If the first acquisition returns zero, the second sequence changes `0xC8` to a valid receiver, and the cached second result is nonzero, initial zero validation does not fail. Further behavior depends on subsequent calls.

3. **Cached second result is zero.** Return is 0 even if `0xCC` subsequently contains a nonzero word. That field is not reread for this check.

4. **Second receiver changes during validation.** If first validation succeeds but changes `0xCC`, second validation uses the changed receiver without another null check. A zero receiver does not establish a clean return 0.

5. **Validation returns zero.** Zero from first validation prevents second validation and wrappers. Zero from second validation prevents wrappers and selector construction.

6. **Repeated operation returns zero.** After successful validation, a zero repeated `0x44` return is still passed as the wrapper constructor’s sixth argument.

7. **Static word changes during a request.** If the relevant size request changes K-endpoint, K-middle, K-third, or K-duration, the subsequent use-site read consumes the then-current word, not an earlier snapshot.

8. **Default and selector 0 differ.** Selector 25 constructs the default scalar pair `0x00FF0000`, 0 and retains selector 25. Selector 0 instead constructs `0x00FF0000`, `0x00FF0000`.

9. **Special argument ordering.** Selectors 5/23 reverse the second combination’s scalar order and use final words 0/`0x00FFFFFF`. Selector 22 supplies combinations in order `0x10C`, `0x118`, `0x110`, `0x114`.

10. **Final extraction precedes writes.** Given a readable final result containing W at offset 4, W is read before the selector write, then stored at `0xBC`. Submission follows; return 1 does not prove acceptance or retention.

## Uncertainties

The following remain **documented_only**:

- Values, mutability, and semantic meanings of all five designated static words.
- Numeric units, resource types, and object semantics.
- Allocation behavior, internal failure handling, ownership, retention, release, and reference counting.
- Dependency modifications to globals, destination fields, or constructed objects.
- Complete indirect-call signatures and whether four-byte output areas satisfy their actual contracts.
- Hidden calling-convention details surrounding F-f13aa1869bea.
- Signed-overflow behavior for origin additions.
- Relative ordering of independent argument reads where not established by the representation.
- Invalid-input, exceptional, concurrent, and post-submission behavior.

Unknown behavior is not replaced with cleanup, fallback, null tolerance, or preservation assumptions.

## Evidence

**Established static evidence:** the supplied representation supports the call relationships, selector partitions, four-byte accesses, offsets, literal arguments, short-circuit decisions, cached-second-result check, fresh resource-field reads, static-word read boundaries, construction argument order, and final read/write ordering described above.

**Inferred intent:** allocation, timing, interpolation, effect construction, and submission are descriptive interpretations, not verified dependency semantics.

**Verification status:** static analysis only. No runtime tests have been performed. Dependency implementations, static-word contents, and complete calling-convention information were not supplied.
