<!-- Trusted provenance: F-ffeab38be44c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ffeab38be44c

## Purpose

F-ffeab38be44c performs selected stores into a caller-supplied record and, for a nonzero request, invokes a dependency that supplies a 32-bit auxiliary value. A nonzero auxiliary value triggers a further external operation.

The established contract is narrower than complete record initialization:

- An initial dependency runs before any explicit record store.
- Six record stores occur on every normally progressing path.
- A zero request skips auxiliary processing and yields status 1.
- A nonzero request is passed unchanged to F-fab3799b3190.
- That dependency’s result is stored at record offset 8, including when it is zero.
- A nonzero auxiliary result additionally causes a narrowed request store and an external invocation.
- The return value combines the first supplied word with a 32-bit status.

Obtaining auxiliary storage and populating it from a source is an inferred intent, not an established allocation or copying contract. Dependency side effects are unknown. In particular, record stores performed before a dependency call do not establish that those fields retain their values after that call.

## Interface

### Inputs

The function accepts seven ordered inputs:

| Position | Contract name | Represented width | Established use |
|---|---|---:|---|
| 1 | Record address | 32-bit address model | Base for explicit record stores |
| 2 | First word | 32 bits | Stored at offset 0; forms the upper 32 result bits |
| 3 | Second word | 32 bits | Stored at offset 4 |
| 4 | Byte field | 8 bits | Stored at offset 14 |
| 5 | Halfword field | 16 bits | Stored at offset 16 |
| 6 | Source value | 32 bits | Second argument to the final external operation |
| 7 | Request | Signed 32-bit integer | Controls auxiliary processing; passed unchanged to dependencies; conditionally narrowed for storage |

“Source value” and “request” describe their visible uses without imposing additional semantics. The evidence does not establish that the source value denotes readable memory or that the request is a byte count.

### Record layout

Offsets below are byte offsets from the record address.

| Offset | Store width | Value | Condition |
|---:|---:|---|---|
| 0 | 4 bytes | First word | Common path |
| 4 | 4 bytes | Second word | Common path |
| 8 | 4 bytes | Result from F-fab3799b3190 | Nonzero request, after that dependency returns |
| 12 | 2 bytes | Low 16 bits of request | Nonzero auxiliary result |
| 14 | 1 byte | Byte field | Common path |
| 16 | 2 bytes | Halfword field | Common path |
| 28 | 4 bytes | Zero | Common path |
| 32 | 4 bytes | Zero | Common path |

The greatest explicitly accessed byte offset is 35. A contiguous record containing all these accesses therefore requires at least 36 bytes. The complete record size is not established.

This function performs no explicit stores to offset 15 or offsets 18–27. Stores to offsets 8–13 depend on the selected path. These omissions do not establish that the omitted bytes remain unchanged across dependency calls.

### Result

On normal completion, the result is a 64-bit value:

- Bits 63–32 contain the first word.
- Bits 31–0 contain status 0 or 1.

The status is determined as follows:

| Condition | Status |
|---|---:|
| Request is zero | 1 |
| Request is nonzero and F-fab3799b3190 returns zero | 0 |
| Request is nonzero and F-fab3799b3190 returns nonzero, followed by normal return from the final operation | 1 |

The upper result component comes from the supplied first word, not from a later read of record offset 0. A dependency’s modification of that record field therefore does not itself change the specified upper result component.

This describes numeric bit placement, not the memory byte order of a stored return value.

### Preconditions

The record address must permit every explicit store reached by execution, with the access permissions and alignment required by the target environment. No visible null, bounds, or alignment validation precedes these stores.

Dependency-specific preconditions remain unknown. The visible function does not establish:

- Which request values F-fab3799b3190 accepts.
- Whether its nonzero result denotes valid writable storage.
- Whether the source value denotes valid readable storage.
- What relationships, including overlap, are permitted among the record, source value, and auxiliary result.

## Behavior

### Initial invocation and common stores

F-8f35d344fb5b is invoked first, with no explicit arguments. Its result is not used.

If it returns normally, the function performs these explicit stores in order:

1. First word at offset 0.
2. Second word at offset 4.
3. Byte field at offset 14.
4. Halfword field at offset 16.
5. A 32-bit zero at offset 28.
6. A 32-bit zero at offset 32.

These stores precede any invocation of F-fab3799b3190.

The ordering is established by the supplied static representation. It is not a guarantee of atomicity, cross-thread synchronization, or a particular machine-instruction sequence.

F-8f35d344fb5b may have unknown side effects before these stores. It must not be assumed to preserve global state, preserve the record through aliases, initialize omitted fields, or release resources.

### Zero request

A request of zero bypasses both later dependencies.

After the common stores, the function returns the first word in the upper result component and status 1 in the lower component.

On this path, the function itself does not read or write offsets 8–13. It does not explicitly clear an existing auxiliary value or recorded request there. However, preservation of their entry values is not guaranteed: F-8f35d344fb5b has already run and may have modified the record through an unknown access path.

No explicit release operation occurs on this path.

### Nonzero request

Every nonzero signed 32-bit request selects auxiliary processing. This includes negative values.

After the common stores, F-fab3799b3190 is invoked with the original full-width request. There is no visible validation, rounding, saturation, absolute-value conversion, or narrowing before this call.

On its normal return, the function:

- Classifies the 32-bit result as zero or nonzero.
- Uses that classification to determine status.
- Stores the complete 32-bit result at record offset 8.

The offset-8 store occurs for both zero and nonzero results. No prior value at that offset is explicitly read.

The dependency may modify the record or other state during its execution. Consequently, the earlier common stores specify events before the call, not guaranteed final values after it.

### Zero auxiliary result

If F-fab3799b3190 returns zero:

- The common stores have occurred before the dependency invocation.
- After the dependency returns, the function explicitly stores a 32-bit zero at offset 8.
- The function makes no explicit store to offsets 12–13.
- The final external operation is not invoked.
- Normal completion returns status 0.

The function itself performs no rollback. It also does not reapply the common stores after the dependency returns.

These facts do not establish that failure leaves a partially updated record, that common fields retain their assigned values, or that previous field values are restored. F-fab3799b3190 may have modified or restored those fields through aliases or global state. Apart from the explicit post-call zero store at offset 8, the failure path does not establish other fields’ post-call contents.

### Nonzero auxiliary result

If F-fab3799b3190 returns any nonzero 32-bit result, the function:

1. Stores that result at offset 8.
2. Stores the low 16 bits of the request at offset 12.
3. Invokes F-unresolved-1 with three ordered arguments:
   - The nonzero auxiliary result.
   - The source value.
   - The original full-width request.
4. Returns status 1 if the invocation returns normally.

Both record stores precede the final invocation. The function does not read the stored fields back to form the invocation’s arguments.

No return value from F-unresolved-1 is used to determine status. No explicit check of destination contents or other success indication follows it. Status 1 therefore means that the visible control flow took the nonzero-result path and completed normally; it does not independently certify the external operation’s semantic success.

F-unresolved-1 may modify the record or relevant global state. The values stored before its invocation are not guaranteed final record contents.

### Widths and arithmetic

The request’s full 32-bit value controls the zero test and is passed to both later dependencies where applicable.

The offset-12 store retains only the low 16 bits:

| Original request | Stored 16-bit pattern |
|---:|---|
| 65,535 | `0xFFFF` |
| 65,536 | `0x0000` |
| −1 | `0xFFFF` |

There is no visible overflow rejection or saturation. A zero pattern at offset 12 does not imply that the original request was zero.

The auxiliary result is tested only for zero versus nonzero. A result with its high bit set is not rejected by a signed-positive test.

Record accesses use fixed offsets in the represented 32-bit address model. Valid behavior at address-space boundaries, including wrapping address calculations, is not established.

## Side effects

The established direct side effects are the ordered record stores and dependency invocations described above.

There are no explicit reads of existing record fields. Their previous contents do not directly select a branch in this function. Dependencies may nevertheless read or modify those contents through access paths not shown here.

No explicit destruction, release, or ownership-transfer operation appears:

- A previous offset-8 value is not explicitly read or released before replacement on a nonzero-request path.
- A zero request does not explicitly clear or release an existing auxiliary value.
- A zero auxiliary result causes an explicit zero store at offset 8.
- No explicit cleanup follows the final external invocation.

These observations do not establish a leak, caller ownership, callee ownership, or absence of dependency-managed cleanup.

Execution is not visibly transactional. There is no explicit recovery handler or rollback. If a store faults or a dependency fails to return normally, the evidence does not establish a normal result or final record state.

Aliasing is not visibly prohibited. If a dependency can reach the record, it may alter fields regardless of earlier stores. If the source value or auxiliary result denotes overlapping storage, the final operation’s behavior depends on its unknown overlap contract.

## Dependencies

| Opaque ID | Invocation conditions and arguments | Established use of result |
|---|---|---|
| F-8f35d344fb5b | First invocation; no explicit arguments | Result unused |
| F-fab3799b3190 | Nonzero request only; receives the full-width request | Result stored at offset 8; zero/nonzero classification controls status and the final invocation |
| F-unresolved-1 | Nonzero auxiliary result only; receives auxiliary result, source value, and full-width request | Result unused |

F-unresolved-1 is a document-local opaque identifier for the external dependency not identified by the supplied dependency map.

No dependency is assumed to preserve globals or record contents. Their allocation, release, retention, asynchronous behavior, error signaling, and normal-return guarantees are unresolved.

## Acceptance examples

These are conditional static acceptance examples, not executed tests. Each assumes valid reached record accesses and normal return from invoked dependencies. Record-store assertions describe explicit events, not preservation against dependency side effects.

### Zero request with existing auxiliary fields

Given request 0:

- F-8f35d344fb5b is invoked before the six common stores.
- Neither later dependency is invoked.
- This function performs no explicit store at offsets 8–13.
- The returned upper component is the first word; the lower component is 1.

Existing auxiliary fields are not explicitly cleared. Their entry values are not guaranteed to survive the initial dependency.

### Failed nonzero request

Given request 24 and a zero return from F-fab3799b3190:

- The six common stores occur before F-fab3799b3190 receives 24.
- After that call returns, offset 8 receives an explicit 32-bit zero.
- No explicit store occurs at offsets 12–13.
- F-unresolved-1 is not invoked.
- The returned status is 0.

The function performs no rollback and does not repeat the common stores. If the dependency changed or restored common fields, this path does not undo those dependency effects. No final values for those fields are required by this example.

### Successful nonzero request

Given request 24 and a nonzero auxiliary result:

- Offset 8 receives the auxiliary result after F-fab3799b3190 returns.
- Offset 12 then receives the 16-bit value 24.
- F-unresolved-1 receives the auxiliary result, source value, and full-width 24, in that order.
- Normal completion returns status 1.

The example requires neither particular destination contents nor preservation of the record across F-unresolved-1.

### Request exceeding the recorded width

Given request 65,536 and a nonzero auxiliary result:

- F-fab3799b3190 receives full-width 65,536.
- Offset 12 receives the 16-bit zero pattern.
- F-unresolved-1 is still invoked, with full-width 65,536 as its third argument.
- Normal completion returns status 1.

The narrowed store must not be treated as the request supplied to either dependency.

### Negative request

Given request −1:

- Auxiliary processing is selected.
- F-fab3799b3190 receives −1 unchanged.
- A zero auxiliary result selects status 0.
- A nonzero auxiliary result causes an offset-12 store of `0xFFFF` and a final invocation whose third argument is the original −1.

Whether either dependency accepts that request remains unresolved.

## Uncertainties

The following are **documented_only**:

- Complete record size, type, packing, alignment, and field meanings.
- Target byte order.
- The initial dependency’s purpose and side effects.
- Whether F-fab3799b3190 allocates storage or what a nonzero result guarantees.
- Whether F-unresolved-1 copies data, and its overlap, error, retention, and ownership rules.
- Valid request ranges, including negative values and values exceeding 16 bits.
- Dependency access to the record and global state.
- Final contents of fields exposed to dependency side effects.
- Required initialization and ownership of omitted fields.
- Behavior on invalid addresses, access faults, abnormal dependency completion, or concurrent access.

The inferred storage-acquisition and population intent does not resolve these unknowns.

## Evidence

Established behavior is derived solely from the supplied static function representation and opaque dependency map: input widths, fixed-offset stores, branch conditions, call ordering, argument flow, narrowing, and return-value composition.

The evidence establishes that common stores precede F-fab3799b3190 and that a zero result is followed by an explicit zero store at offset 8. It does not establish preservation of the common stores across that dependency.

No runtime tests, dependency implementation inspection, memory tracing, or target execution have been performed.
