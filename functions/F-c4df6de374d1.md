<!-- Trusted provenance: F-c4df6de374d1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c4df6de374d1

## Purpose

F-c4df6de374d1 prepares a destination object using two resource collections and a signed mode selector, then submits a mode-dependent constructed object.

The established behavior comprises resource acquisition, backing-address selection, descriptor binding, object construction, destination updates, and external configuration. A two-input visual effect is an **inferred intent**, not an established output: the supplied evidence does not define rendering, pixel interpretation, or display behavior.

The 32-bit result is:

- **0:** an explicitly checked collection, resource, or backing-address condition failed.
- **1:** the final submission dependency returned normally.

Neither result establishes ownership transfer or successful rendering. Failure is nontransactional.

## Interface

### Arguments and result

| Argument | Width and interpretation |
|---|---|
| Destination | 32-bit address of mutable object storage |
| Mode | Signed 32-bit selector |
| First collection token | Opaque 32-bit value resolved through F-418cc7cf316c |
| Second collection token | Opaque 32-bit value resolved through F-418cc7cf316c |
| Return value | 32-bit status, exactly 0 or 1 on the explicit normal-return paths |

The destination is not checked for null. Collection resolution results, allocation results, descriptor results, and constructed-object results are also unchecked.

### Destination storage

Every explicit destination access is four bytes wide.

| Offset | Role |
|---|---|
| `0xB8` | Original mode |
| `0xBC` | Value obtained from the selected object's offset `0x04` |
| `0xC0`, `0xC4` | Descriptors for the first and second collections |
| `0xC8`, `0xCC` | First resource references |
| `0xD0`, `0xD4` | Second resource references, possibly cleared during backing selection |
| `0xD8`, `0xDC` | Third resource references, possibly replaced during backing selection |
| `0xE0`–`0x108` | Mode-dependent scalar-object references |
| `0x10C`–`0x118` | Mode-dependent combined-object references |
| `0x11C` | Primary timing-like object |
| `0x120`, `0x124` | Additional timing-like objects |
| `0x128`, `0x12C`, `0x130` | Adapter references |
| `0x134` | Sequence-like object |

The highest explicit access ends at `0x137`; this does not establish the destination's complete required size. Dependencies may access additional storage. Unused fields are not explicitly cleared.

### Indirect interfaces and preconditions

Resolved collections expose a dispatch-table entry at byte offset `0x08` for a count-like query and one at `0x10` for indexed retrieval. Retrieval receives the resolved interface, an index, and two zeros. The query's complete calling convention is unresolved: the supplied representation shows no explicit arguments.

Resources expose an entry at dispatch-table offset `0x44`. It receives the resource and a writable four-byte size-output address, and returns a 32-bit backing address.

Normal completion requires accessible object storage, callable interfaces, usable backing addresses, and constructor results suitable for their later uses. These are caller/environment obligations, not conditions comprehensively validated here.

## Behavior

### Observable phases

The phases are ordered: initial setup and environment sampling; primary timing construction; acquisition from both collections; backing selection for both collections; descriptor construction and binding; mode-dependent construction; completion and submission.

An explicit resource failure stops subsequent phases but does not undo completed work. No explicit zero-return branch exists after successful backing selection.

### Initial setup and environment sampling

F-0833507dd855 receives the destination and mode before F-979606fd565e receives the destination and an unresolved static value, designated **K-initial**.

An initial handle comes from F-bb50a072e902 with argument 1. F-7e4f952e879e precedes F-e10d3ae06e3b; the latter's result is compared with exactly 1. F-ab0bc45e128a receives the handle, that Boolean comparison, 0, and 1. F-f9be259cb869 then receives the same handle and 1.

A second, independent F-7e4f952e879e/F-e10d3ae06e3b pair selects dimension **D**:

| Second query result | D |
|---|---:|
| Exactly 1 | 576 |
| Anything else | 480 |

The other dimension is 720. The first query is not reused, so initial configuration and dimension selection may reflect different query results.

Primary timing construction requests `0x34` bytes through F-8157a180d901 before querying F-380d68353221. F-dff2a180229b receives the allocation result, query result plus 150, 2000, and three zeros. Its result is stored at `0x11C`.

All these operations precede every explicit failure return.

### Collection acquisition

The first collection is fully acquired before acquisition of the second begins. Each count query and each retrieval has its own preceding F-418cc7cf316c resolution of the corresponding token; resolved interfaces are not cached between operations.

For each collection:

| Acquisition decision | Resulting behavior |
|---|---|
| Initial count equals zero | Immediate return of 0 |
| Initial count is nonzero | Retrieve index 0 and store its result |
| Fresh count is unsigned-less-than 2 | Store zero as the second resource |
| Otherwise | Retrieve index 1 and store its result |
| Another fresh count is unsigned-less-than 3 | Store zero as the third resource |
| Otherwise | Retrieve index 2 and store its result |

The first collection's fields are `0xC8`, `0xD0`, `0xD8`; the second's are `0xCC`, `0xD4`, `0xDC`.

Only the initial count is tested for equality with zero. Later thresholds are unsigned comparisons. For example, a count bit pattern of `0xFFFFFFFF` does not satisfy either “below 2” or “below 3.”

Retrieved references are not checked during acquisition. Both collections' acquisition operations finish before any backing-address validation.

### Backing-address contract

Let **N = 720 × D**.

| Quantity | D = 480 | D = 576 |
|---|---:|---:|
| N | 345,600 | 414,720 |
| N/4 | 86,400 | 103,680 |
| N/2 | 172,800 | 207,360 |
| N + N/4 | 432,000 | 518,400 |
| N + N/2 | 518,400 | 622,080 |

The first collection is processed before the second. Each produces three addresses, designated **A**, **B**, and **C**; “plane-like” is descriptive, not a format guarantee.

The current first-resource reference must be nonzero. Its mapping method supplies A and unsigned four-byte size **S**. A zero reference or zero A returns 0.

Selection of B has two alternatives:

| Condition | B and associated state |
|---|---|
| S < N + N/4 | Map the current second resource. Its reference and returned address must be nonzero. Its size output becomes **T**. |
| S ≥ N + N/4 | B is A + N. Copy the current second-resource reference into the third-resource field, then clear the second-resource field. T is zero. |

Selection of C depends on both sizes:

| Condition | C |
|---|---|
| S < N + N/2 **and** T < N/2 | Map the current third resource; its reference and returned address must be nonzero |
| Otherwise | B + N/4 |

The size output from a separately mapped third resource is not subsequently used by this function.

Equality selects the derived-address alternative at each threshold. In the partially packed case, the third resource candidate is the former second-resource reference because reassignment has already occurred. The originally acquired third reference is displaced without an explicit release.

No minimum capacity is independently enforced for a separately mapped third resource. A separately mapped second resource may be accepted below N/4 if a third resource is also mapped. There are no explicit alignment, overlap, address-overflow, or backing-range checks.

### Descriptor contract

Only after both collections' backing selection succeeds are descriptors created, in collection order.

Each F-798fb9f4fe09 call receives the ordered values 0, D, 720, 720, 2, followed by four zeros. The result is stored in the corresponding descriptor field before F-aaa12137cb38 receives that returned descriptor, A, B, C, and zero.

The first binding completes before the second descriptor is constructed. Binding uses the constructor's returned descriptor value, not an explicit reread of its destination field. Neither descriptor is validated.

### Mode-dependent object contract

The following role names describe call relationships only:

| Role | Allocation request | Construction dependency and remaining arguments |
|---|---:|---|
| Scalar | `0x18` | F-545766d274bf: scalar value |
| Combined object | `0x24` | F-2b6fe108bb2f: driver, first scalar reference, second scalar reference |
| Adapter A | `0x20` | F-94cce93f71d7: timing reference, scalar reference |
| Adapter B | `0x20` | F-bdf1f57d9419: timing reference, scalar reference |

Each construction receives its allocation result first. Each returned reference is stored at its designated destination offset before subsequent construction.

**P** denotes the current reference at `0x11C`. References used by later dependencies are read from their destination fields at the later use; they are not guaranteed to remain equal to earlier constructor results. Allocation calls also precede the destination reads needed by their associated constructors.

Modes 1, 3, 15, and 24 update the primary timing-like object before creating scalars. F-380d68353221 supplies a fresh value; F-eef117f98f87 receives the current P, that value plus 150, unresolved static value **K-retime**, and three zeros.

Every final constructor receives its allocation first and the current descriptors from `0xC0` and `0xC4` next.

#### Modes 0 and unrecognized modes

The scalar references at `0xE0` and `0xE4` correspond to values `0xFF0000` and:

- `0xFF0000` for mode 0;
- zero for every unrecognized mode.

The combined object at `0x10C` uses P and those scalars. Final construction uses F-e5d19bbe2cd6, allocation `0x4C`, and `0x10C`.

Unrecognized modes include negative values and all values other than 0, 1, 3, 5, 15, 21, 22, 23, and 24. The mode is not normalized.

#### Modes 1, 15, and 3

After the timing update, three scalar references are stored in ascending order at `0xE0`, `0xE4`, and `0xE8`.

| Modes | Ordered scalar values | Final constructor |
|---|---|---|
| 1, 15 | K-scalar, `0x2D00000`, `0x30000` | F-30eab602b0c9 |
| 3 | `0xA0000`, `0x1680000`, `0x30000` | F-f8339827812b |

**K-scalar** is an unresolved static value read for its construction call.

Adapter A at `0x128` uses P and `0xE8`. The combined object at `0x10C` uses that adapter and scalars `0xE0`, `0xE4`.

Final allocation is `0x4C`. Additional final arguments are `0x10C`, followed by zero only for mode 3.

#### Modes 5 and 23

Scalars at `0xE0`, `0xE4`, `0xE8` correspond to `0xFF0000`, zero, and `0x20000`.

Two branches of a sequence are constructed in this order:

| Branch | Timing object | Adapter A | Combined object and scalar order |
|---|---|---|---|
| First | `0x120`: start read from current P's offset `0x1C` | `0x128`, using `0x120` and `0xE8` | `0x10C`, using `0xE0`, `0xE4` |
| Second | `0x124`: fresh read from current P's offset `0x1C`, plus 1000 | `0x12C`, using `0x124` and `0xE8` | `0x110`, using `0xE4`, `0xE0` |

Each timing object uses allocation `0x34` and F-dff2a180229b with the stated start, 1000, and three zeros. The primary reference and its start field are reread for the second timing object; the first start is not cached.

Before sequence allocation, two temporary four-byte duration entries are set to 1000 and two combined references are captured from `0x10C`, then `0x110`. F-8157a180d901 receives `0x28`, after which F-f13aa1869bea produces the sequence reference stored at `0x134`. The latter call's argument interface is unresolved.

A fresh F-380d68353221 query precedes F-8acbfc8a8dc9. Configuration receives the current sequence reference, query result, count 2, the duration array, and the captured reference array. Later mutations of the combined-object fields do not themselves recapture those array entries.

Final construction uses F-17efb932f3b3, allocation `0x4C`, and the current `0x134`.

#### Mode 21

The first scalar pair, at `0xE0` and `0xE4`, corresponds to `0xB40000` and `0x2D00000`. Its combined object at `0x10C` uses P.

Only after that combined object is stored is the second pair constructed at `0xE8`, `0xEC`, with values `0xFF0000`, zero. Its combined object at `0x110` also uses P.

Final construction uses F-2efc66cae8e0, allocation `0x54`, and additional arguments `0x10C`, `0x110`, zero.

#### Mode 22

Four construction groups complete in the following order. Scalar entries within each group are constructed in listed order.

| Group | Scalar offsets and respective values | Adapter | Combined object |
|---|---|---|---|
| First | `0xE0`: `0xF00000`; `0xE4`: `0x2D00000`; `0xE8`: `0x20000` | B at `0x130`, using P and `0xE8` | `0x10C`, using `0x130`, `0xE0`, `0xE4` |
| Second | `0xEC`: `0x5A0000`; `0xF0`: `0x1680000`; `0xF4`: `0x30000` | A at `0x128`, using P and `0xF4` | `0x110`, using `0x128`, `0xEC`, `0xF0` |
| Third | `0xF8`: (D/8) × 65,536; `0xFC`: (D/2) × 65,536 | Reuses current `0x128` | `0x114`, using `0x128`, `0xF8`, `0xFC` |
| Fourth | `0x100`: `0xFF0000`; `0x104`: zero; `0x108`: `0x30000` | A at `0x12C`, using P and `0x108` | `0x118`, using `0x12C`, `0x100`, `0x104` |

Final construction uses F-399818ba8209 and a 100-byte allocation. Additional arguments are `0x10C`, `0x118`, `0x110`, `0x114`, zero, in that order.

#### Mode 24

After the timing update, the first group creates scalars at `0xE0`, `0xE4`, `0xE8` with values `0x2D00000`, `0x1680000`, `0x20000`; Adapter A at `0x128` uses P and `0xE8`; combined object `0x10C` uses that adapter and the first two scalars.

The second group follows, with scalars at `0xEC`, `0xF0`, `0xF4` corresponding to `0xFF0000`, zero, `0x20000`; Adapter A at `0x12C` uses P and `0xF4`; combined object `0x110` uses that adapter, `0xEC`, `0xF0`.

Final construction uses F-9a20ad500ccb, allocation `0x54`, and additional arguments `0x10C`, `0x110`, 1.

### Completion

The selected object's four-byte field at offset `0x04` is read without validating the object. That value is written to destination `0xBC` before the original mode is written to `0xB8`.

F-bb50a072e902 supplies a new handle with argument 1. F-5a1d348cfcc9 receives that handle with setting/value pairs in this exact order: **5/1, 0/1, 1/0, 2/0, 3/0, 4/0**. F-5032ac6bc151 then receives the handle.

F-7a89f2f7fd9a supplies the submission handle. F-4b539170a43a receives it and the selected object. Return value 1 follows normal return from this call; no acknowledgment is examined.

## Side effects

Destination writes and dependency effects are incremental. There is no explicit rollback, deallocation, resource release, unmapping, or restoration of overwritten references.

Passing storage or references to dependencies does not establish transfer, retention, reference counting, or release responsibilities. In particular, the lifetime requirements of the sequence's temporary arrays remain unknown.

Unknown dependencies may mutate globals, destination fields, referenced objects, or other accessible memory. Accordingly:

- Separate environment and time queries remain separate observations.
- Static values are sampled at their respective uses, not guaranteed immutable across calls.
- Later destination reads must not be replaced by cached constructor results.
- No ordering between argument reads within a single call expression is established beyond their occurring for that call.

## Dependencies

The tables and behavior sections define dependency obligations only at this caller boundary; they do not specify dependency internals.

| Boundary | Opaque IDs |
|---|---|
| Destination setup | F-0833507dd855, F-979606fd565e |
| Environment/configuration | F-bb50a072e902, F-7e4f952e879e, F-e10d3ae06e3b, F-ab0bc45e128a, F-f9be259cb869 |
| Allocation/time | F-8157a180d901, F-380d68353221 |
| Timing construction/update | F-dff2a180229b, F-eef117f98f87 |
| Collection resolution | F-418cc7cf316c |
| Descriptor construction/binding | F-798fb9f4fe09, F-aaa12137cb38 |
| Scalars/adapters/combinations | F-545766d274bf, F-94cce93f71d7, F-bdf1f57d9419, F-2b6fe108bb2f |
| Sequence | F-f13aa1869bea, F-8acbfc8a8dc9 |
| Final constructors | F-e5d19bbe2cd6, F-30eab602b0c9, F-f8339827812b, F-17efb932f3b3, F-2efc66cae8e0, F-399818ba8209, F-9a20ad500ccb |
| Completion/submission | F-5a1d348cfcc9, F-5032ac6bc151, F-7a89f2f7fd9a, F-4b539170a43a |

Indirect collection/resource methods have no supplied opaque IDs; their dispatch offsets identify the documented interfaces.

## Acceptance examples

These are conditional static expectations, not executed tests. Except where stated otherwise, dependencies return normally and introduce no additional relevant mutations.

1. **Empty first collection:** Initial count zero returns 0 after primary timing construction, without resource retrieval or submission.

2. **Empty second collection:** First-collection acquisition writes remain visible. No backing mapping has begun.

3. **Fully packed storage:** With D = 480 and first size 518,400, addresses are A, A + 345,600, A + 432,000. Neither additional resource is mapped. The third-resource field receives the former second-resource reference; the second field becomes zero.

4. **Partial packing boundary:** With D = 480 and first size exactly 432,000, B is A + 345,600, but a third mapping is required. Its candidate is the former second resource, not the originally acquired third resource. A missing candidate returns 0 after the reassignment.

5. **Separate second-resource equality:** With D = 480, first size below 432,000, and second size exactly 172,800, C is B + 86,400 without mapping the third resource.

6. **Second-collection mapping failure:** A zero backing address there returns 0 after any first-collection mapping and reassignment, but before descriptor construction.

7. **Independent environment samples:** First query result 1 and second result 0 yield initial Boolean true but D = 480.

8. **Unrecognized mode:** Mode −1 uses scalar values `0xFF0000`, zero and F-e5d19bbe2cd6. On completion, `0xB8` receives −1.

9. **Dimension-dependent scalars:** Mode 22 supplies values `0x003C0000`, `0x00F00000` for D = 480, or `0x00480000`, `0x01200000` for D = 576. The destination fields contain scalar-object references, not these scalar values directly.

10. **Repeated primary-start observation:** In mode 5, if intervening calls change the primary start field, the second additional timing object uses the later reading plus 1000.

11. **Completion:** Return 1 implies the offset-4 read, destination completion writes, ordered setting calls, and submission call completed normally. It does not prove rendering or ownership transfer.

## Uncertainties

The following remain **documented_only**:

- Values and meanings of K-initial, K-retime, and K-scalar.
- Domain types, dimension orientation, format value 2, scalar interpretation, and time units.
- Complete calling conventions for count queries and F-f13aa1869bea, including its relationship to the preceding allocation.
- Dependency retention, ownership, mutation, and destruction behavior.
- Fault or exception behavior from invalid interfaces, failed allocations, invalid constructed objects, or inaccessible memory.
- Collection stability, mapping lifetime, concurrency, and reentrancy requirements.

Arithmetic is represented using 32-bit quantities. Both dimension products, all thresholds, and the mode-22 dimension-derived scalar values fit signed 32-bit range. Query additions of 150, start additions of 1000, and backing-address additions lack visible overflow protection. Exact overflow and address-wrap behavior require execution-model evidence not supplied here.

## Evidence

Established claims derive from the supplied static representation: call boundaries, explicit constants, four-byte accesses, dispatch offsets, comparisons, construction relationships, and observable operation order.

“Timing-like,” “scalar,” “adapter,” “combined,” “sequence-like,” and “plane-like” are descriptive roles. Visual-transition intent and fixed-point interpretation are inferences, not dependency guarantees.

No implementation access, dependency inspection, runtime execution, or tests have been performed. The acceptance examples express conditional consequences of static evidence only.
