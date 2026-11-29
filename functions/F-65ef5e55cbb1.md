<!-- Trusted provenance: F-65ef5e55cbb1; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-65ef5e55cbb1

## Purpose

F-65ef5e55cbb1 scans a caller-specified number of positions in an outer collection. For every outer element whose 32-bit comparison field equals a supplied selector, it obtains an inner collection and an inner count, then scans that many inner positions.

Each inner element is compared against a value captured from shared state. When an inner element matches, the function reads a 32-bit word through a pointer stored in that element and writes the word to the caller’s output location.

The function does not stop after a match. Multiple matches can produce multiple output writes. If no qualifying inner element is encountered, this function performs no direct output write.

These are established behaviors of the supplied static representation. The meanings of the collections, selector, shared comparison value, and copied word are unknown. In particular, neither “lookup result” semantics nor ownership transfer is established.

## Interface

The function has five inputs and no return value:

| Position | Input | Contract |
|---|---|---|
| 1 | Unused word | A 32-bit value that the visible body neither reads nor forwards. |
| 2 | Outer collection reference | An opaque 32-bit value passed to F-0ff4e60503e7 for each outer lookup. |
| 3 | Outer count | An unsigned 32-bit bound controlling the number of outer iterations. |
| 4 | Outer selector | A signed 32-bit value compared for equality with the field at byte offset 4 of each returned outer element. |
| 5 | Output address | An address at which a 32-bit word is written whenever an inner element qualifies. |

The scalar-width description follows the supplied representation: 32-bit words and integers, unsigned 32-bit counters, and signed 16-bit lookup-index narrowing. Pointer width is not independently established by the text. Pointer-bearing fields must therefore be interpreted using the target’s actual pointer representation, not assumed to be portable serialized 32-bit addresses.

The output address is not initialized, cleared, or directly read by this function. A valid writable output location is required whenever execution reaches an output assignment. A null output address is not rejected explicitly; it is unused by the visible body if no output assignment occurs.

Both outer and inner lookups use the same element-access dependency, F-0ff4e60503e7. The caller-visible layouts required by subsequent accesses are:

- **Outer element:** a readable 32-bit comparison field beginning at byte offset 4.
- **Inner element:** a readable 32-bit comparison field beginning at byte offset 4 and, when that field matches, a readable pointer-bearing field beginning at byte offset 8.
- **Inner payload:** the pointer read from offset 8 must designate a readable 32-bit word.

No other element fields are read directly. Required alignment, address validity, object extent, and pointer lifetime follow from the target’s memory-access rules; the function provides no validation.

## Behavior

### Outer traversal

The outer traversal begins at counter value zero and continues while the unsigned counter is less than the supplied outer count. The counter increases by one after each completed outer iteration.

The count is not obtained from the outer collection. The supplied count alone controls how many lookup calls are attempted. A count exceeding the collection’s supported range is not detected locally.

For each outer position, the function:

1. Calls F-0ff4e60503e7 with the outer collection reference and the current position after signed 16-bit narrowing and widening.
2. Reads the 32-bit comparison field at byte offset 4 of the returned element.
3. Compares that field with the original outer selector.
4. Performs the inner-processing sequence only when the values are equal.

The original selector remains the outer comparison criterion throughout the invocation. A separate temporary storage slot is initially assigned that selector, but subsequent changes to that slot do not replace the outer comparison criterion.

An outer mismatch causes no inner-collection acquisition, inner-count request, shared comparison-value read, or direct output write for that iteration.

### Lookup-index interpretation

Traversal counters and dependency indices have different widths.

The outer and inner counters are unsigned 32-bit values. Before either counter is passed to F-0ff4e60503e7, it is narrowed to a signed 16-bit value and then widened to the dependency’s integer argument width.

Under the conventional narrowing interpretation of the supplied representation:

- Positions 0 through 32,767 are passed as the same nonnegative values.
- Position 32,768 is passed as −32,768.
- Position 65,535 is passed as −1.
- Position 65,536 is passed as 0.
- The dependency-facing index pattern repeats every 65,536 positions.

This narrowing does not shorten either traversal. For example, an outer count of 65,537 still requests 65,537 outer lookups, including dependency index zero twice.

The exact treatment of out-of-range unsigned-to-signed conversion remains dependent on the represented target semantics. No portable guarantee beyond the visible narrowing operation is established.

For any representable unsigned 32-bit bound, the counter reaches the bound before another iteration is entered. Even with the maximum bound, the visible loop does not require a counter increment from the maximum unsigned value back to zero.

### Inner processing for an outer match

Each matching outer element triggers a fresh inner-processing sequence:

1. F-9d7a092439f5 is called without explicit arguments.
2. Its result is stored in the temporary collection slot.
3. F-d0b90560f1fd is called without explicit arguments.
4. Its result is retained as an unsigned 32-bit inner count.
5. A shared 32-bit comparison value is read and retained for this inner traversal.
6. The inner traversal runs from counter zero up to, but excluding, the retained count.
7. After normal completion of that traversal, F-5d38327d98c6 is called with the address of the temporary collection slot.

This sequence repeats for every outer match. There is no visible caching of an acquired inner collection or count across matching outer elements.

The shared comparison value is captured **after** both no-argument dependencies return. Changes those dependencies make to the shared value can therefore affect the current inner traversal.

The captured comparison value is not reread during that traversal. Likewise, the inner count is obtained once per matching outer element rather than refreshed for every inner lookup.

### Inner traversal and output writes

Each inner iteration calls F-0ff4e60503e7 with the value currently stored in the temporary collection slot and the narrowed inner index.

After the lookup returns, the inner counter is incremented before the element comparison and any payload copy. The function then reads the returned element’s 32-bit field at byte offset 4 and compares it with the captured shared value.

On a mismatch, no payload pointer is read directly by this function and no direct output write occurs.

On a match, the function performs these ordered memory operations:

1. Reads the pointer-bearing field at byte offset 8 of that inner element.
2. Reads one 32-bit word through that pointer.
3. Writes that word to the supplied output address.

The pointer itself is not the output value. The copied value is the 32-bit word it designates.

The function continues scanning after a successful copy. Consequently, absent intervening writes by dependencies or other actors, the final output is the payload word from the last qualifying inner element in the complete nested traversal order.

A later qualifying element writes even if its payload equals the output’s existing value. No equality check suppresses redundant writes.

### Post-traversal dependency call

F-5d38327d98c6 receives the address of the temporary collection slot, not merely the collection value.

For every matching outer element whose inner traversal completes normally, this call occurs exactly once, including when the retained inner count is zero or no inner elements match.

The dependency can potentially inspect or replace the slot’s contents. Its name-independent behavior, ownership effects, and wider side effects are unknown. It must not be assumed to release memory, close a resource, or preserve unrelated state.

The visible body contains no exception handler or guaranteed-cleanup mechanism. If an earlier dependency does not return normally, or a memory access fails, execution of this post-traversal call is not established.

## Side effects

Direct effects established by the visible body are:

- Reads of outer and inner comparison fields.
- One shared comparison-value read per matching outer element.
- Reads of payload pointers and payload words for qualifying inner elements.
- Zero or more 32-bit writes to the output address.
- Calls to four dependencies in the order specified above.
- Updates to temporary storage, including storage whose address is exposed to F-5d38327d98c6.

There is no visible direct allocation, explicit deallocation, output initialization, diagnostic emission, or error-status return.

These observations do not constrain dependency side effects. The dependencies may change shared state, mutate collections, affect memory that aliases the output, or perform resource operations. Preservation of those objects is not established.

Aliasing can affect later behavior. For example:

- An output write that aliases an element’s comparison field can change a subsequent comparison.
- An output write that aliases the shared comparison location does not change the value already captured for the current inner traversal, but can affect a later capture.
- Mutation of collection storage can affect later lookups or field reads.

No snapshot of either collection is created by the visible body.

Ownership of the outer reference, acquired inner reference, returned elements, payload pointers, and output storage is unspecified. Copying a payload word does not itself establish ownership transfer.

## Dependencies

| Opaque function ID | Invocation | Established use | Unknowns |
|---|---|---|---|
| F-0ff4e60503e7 | Collection value and signed, narrowed index | Returns a value subsequently treated as an element address; used for both traversal levels | Bounds behavior, null handling, mutation, pointer lifetime, and failure behavior |
| F-9d7a092439f5 | No explicit arguments | Supplies the value stored in the temporary inner-collection slot | Selection criteria, shared-state effects, ownership, and errors |
| F-d0b90560f1fd | No explicit arguments | Supplies the unsigned 32-bit inner traversal bound | Relationship to the acquired collection, shared-state effects, and errors |
| F-5d38327d98c6 | Address of the temporary collection slot | Called after each normally completed inner traversal | Whether it releases resources, rewrites the slot, retains the address, or changes other state |

No explicit argument connects the acquisition call to the count call. Their apparent relationship through shared or implicit state is inferred intent, not an independently established dependency contract.

## Acceptance examples

These examples are conditional static acceptance cases, not executed tests. Except where noted, they assume valid memory, normally returning dependencies, conventional signed 16-bit narrowing, and no unrelated mutation.

1. **Zero outer count.**  
   No lookup or other dependency call occurs. The function performs no direct output write and no shared comparison-value read.

2. **Outer elements all mismatch.**  
   With outer count three, F-0ff4e60503e7 is called for outer indices 0, 1, and 2. If every returned comparison field differs from the selector, no other dependency is called and no direct output write occurs.

3. **Matching outer element with empty inner traversal.**  
   After the outer comparison succeeds, F-9d7a092439f5 and F-d0b90560f1fd are called in that order. If the count is zero, the shared comparison value is still read, no inner lookup occurs, and F-5d38327d98c6 receives the slot address.

4. **Matching inner element.**  
   If an inner comparison field equals the captured shared value and its offset-8 pointer designates the word `0x12345678`, the output receives that 32-bit word, not the pointer’s address.

5. **Several qualifying inner elements.**  
   If qualifying payload words occur in traversal order as 17, 23, and 41, there are three direct output writes. With no other output mutation, the output finishes as 41.

6. **Several matching outer elements.**  
   Each independently triggers acquisition, count retrieval, shared-value capture, inner traversal, and the post-traversal call. A qualifying payload under a later outer element can overwrite an earlier result.

7. **Shared value changes during an inner traversal.**  
   If the captured value is 7 and a later lookup changes the shared location to 9, remaining comparisons in that traversal still use 7. A subsequent matching outer element captures the value present after its own acquisition and count calls.

8. **Index crosses the signed 16-bit boundary.**  
   With a sufficiently large bound, the lookup after dependency index 32,767 receives −32,768. It is not skipped or clamped.

9. **No qualifying payload with an invalid output address.**  
   The visible body does not dereference the output address if no inner comparison succeeds. This does not establish whole-invocation safety, because dependency behavior and other required memory accesses remain unconstrained.

10. **Invalid pointer on a qualifying inner element.**  
    The function attempts the payload dereference without a null or validity check. No fallback output, explicit error return, or guaranteed post-traversal call is established.

## Uncertainties

The following are **documented_only**:

- Exact target ABI, pointer width, alignment rules, and out-of-range signed-conversion semantics.
- Semantic identities and valid ranges of collection references and selectors.
- Validity and lifetime guarantees for returned element and payload addresses.
- Whether dependency indices are intended to support negative values or repeated positions.
- The source and synchronization of the shared comparison value.
- Whether acquisition and count retrieval describe the same collection state.
- Dependency failure modes, ownership effects, and shared-state preservation.
- Thread safety, reentrancy, atomicity, and behavior under concurrent mutation.
- Whether the output may intentionally alias traversed storage.
- Whether the post-traversal dependency is a cleanup operation.

The nested search-and-copy interpretation is supported by the access pattern. Describing the final dependency as destruction or the result as a particular application-level object would exceed the evidence.

## Evidence

This contract is derived solely from the supplied static function representation and dependency-ID mapping.

Established evidence includes the nested traversal conditions, signed 16-bit index narrowing, field offsets, ordered dependency calls, shared-value capture point, conditional two-stage payload read, repeated output writes, and address-based post-traversal call.

Inferred intent is limited to viewing the operation as a nested selection and payload-copy procedure. Dependency semantics and ownership remain unknown.

No runtime tests, dependency execution, memory inspection, or independent ABI verification have been performed. The acceptance examples specify conditional expected behavior; they do not report observed results.
