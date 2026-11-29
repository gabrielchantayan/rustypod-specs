<!-- Trusted provenance: F-63abcb3a1d18; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-63abcb3a1d18

## Purpose

F-63abcb3a1d18 reads a framed binary stream, obtains or constructs objects, applies properties, processes child records, optionally revisits deferred properties, and invokes a completion callback for each object reaching completion.

The operation is nontransactional. Stream movement, scratch writes, object mutations, and dependency effects precede many possible failures. No rollback is visible.

“Object,” “child,” “import,” and “normalization” describe inferred roles, not established application semantics.

## Interface

### Context and result

The sole explicit argument addresses mutable context storage. The supplied representation uses 32-bit words and pointer-bearing fields.

| Context byte offset | Visible role |
|---|---|
| `0` onward | Scratch payload storage |
| `0x40000` | Stream handle for position operations |
| `0x40004` | Model handle captured at entry; reread for callback |
| `0x40008` | Conditional-normalization argument |
| `0x40010` | Completion callback |
| `0x40014` | Callback user argument |
| `0x400D8` | Low 16 bits provide one construction selector |
| `0x400DA`, `0x400DE` | Alternative 16-bit selectors |
| `0x400E3` | Byte-order conversion flag |

The scratch/control boundary suggests `0x40000` bytes of scratch capacity. Only deferred types `0x34` and `0x35` visibly enforce that payload limit. Other scratch reads can exceed it and potentially reach control fields.

The result is a signed 32-bit status:

- `0`: normal completion.
- `-208`: identifier mismatch on ordinary processing paths, or nonzero polling/status result.
- `-108`: zero result from either child attachment/construction dependency.
- Other nonzero dependency statuses: commonly returned directly, except for the irregular deferred paths below.

There are no visible comprehensive pointer, storage, count, or length checks. Callers must supply storage and dependency-compatible state for all reached accesses. A successful object-construction status is not followed by an independent null-object check.

### Record representation

| Record | Fixed size | Established leading fields |
|---|---:|---|
| Outer header | `0x5C` | Identifier at `0`; declared header size at `4`; object count at `8` |
| Object header | `0x6C` | Identifier at `0`; declared size at `4`; property count at `0x0C`; child count at `0x10` |
| Property header | `0x18` | Identifier at `0`; declared size at `4`; total extent at `8`; type at `0x0C` |
| Child header | `0x4C` | Identifier at `0`; declared size at `4`; total extent at `8`; nested-property count at `0x0C` |

Counts are iterated as unsigned 32-bit values. Payload lengths are unsigned 32-bit differences between total extent and declared header size. Header-extension advances likewise use 32-bit subtraction from the fixed size. No explicit underflow, overflow, or extent-consistency rejection is visible.

Fields passed by address to dependencies may subsequently differ from their initially read values. The contract does not assume those dependencies preserve headers, scratch, objects, context, or shared globals.

## Behavior

### Outer framing and shared-state reads

The model handle is captured before the initial `0x5C`-byte read. A nonzero read status returns directly.

If the conversion flag is nonzero after that read, the first three outer-header words are individually byte-reversed. The identifier is then compared with an expected identifier loaded from shared global storage at that comparison.

For a match, F-e33c4bc19e07 receives the header address, fixed size, and declared size. Its result is ignored. Advancement uses the declared size available after that call. On successful advancement, F-4570bc8c62ec receives storage for a fallback child value.

Object iteration uses the outer count field after these calls. An initially zero count therefore does not independently guarantee zero iterations: the header address was exposed to a dependency.

Before each object, F-d85f682beab3 receives the context. After it returns, a pointer is obtained from shared global storage and dereferenced for the argument to F-474eed775297. A nonzero status produces `-208`. Child polling repeats this ordering when requested by its separate polling condition.

Expected object, property, and child identifiers are also loaded at their respective comparisons, after any conversion dependency. The property expectation is loaded again during deferred revisiting. These values are not established constants; intervening dependencies may change them.

### Object acquisition

Each object begins with a request to clear a `0x1C`-byte temporary application descriptor and with both deferred markers unset.

The object header is read, conditionally converted by F-07e59c307afb, compared against the current global expectation, passed to F-e33c4bc19e07, and followed by advancement over its declared extension. Ordinary failures return immediately.

The construction descriptor includes the captured model handle, a two-short descriptor initialized to `(1, 32)`, the object-mode byte, and a 16-bit context selector:

- Zero mode selects `0x400DA` when another header byte is zero, otherwise `0x400DE`.
- Nonzero mode selects the low 16 bits at `0x400D8`.

If either of two header reference fields is nonzero, F-fed763d460a8 receives the captured model handle and those fields, including a repeated reference argument. A nonzero result adds that reference and `0xFFFFFFFF` to the construction descriptor.

Nonzero mode first attempts retrieval through F-ba8c583097f9. Zero mode, or a zero retrieval result, invokes F-653196d5e64d with an output object location. A nonzero construction status returns directly.

### Initial object writes

Three 32-bit header values are first stored at object offsets `0x19C`, `0x30`, and `0x34`.

The flag writes have this specific order:

1. Snapshot the byte at `0x18C`; replace bit 0 from a header flag and write it.
2. Snapshot the byte at `0x1AC`; replace bit 2 from another header flag and write it.
3. Write `0x18C` again, reusing its earlier snapshot: replace bit 0 and clear bit 2.
4. Write `0x1AC` again, reusing its earlier snapshot: replace both bits 2 and 4 from header flags.
5. Clear the 32-bit field at `0x1A8`.
6. Write `0x1AC` with bit 6 set exactly when a header selector equals `0x20`.
7. Write `0x1AC` again with bit 5 set exactly when that selector equals `0x22`.

Other bits are preserved according to the masks. These are separate byte writes, not an atomic flags update.

A nonzero header value is converted by F-5f26c7ef61cd and stored at `0xC8`; zero causes no direct write there. A nonzero signed 16-bit selector updates the 16-bit field at `0x184`: `1→0`, `2→2`, `3→1`, and all other nonzero values map to zero. Another 32-bit header value is stored at `0x220`.

F-cdf60417d657 then captures the property-start position using the current context stream handle. Failure returns directly.

### First property pass

Every property is read, conditionally converted by F-43f2fd3f9870, compared against the current global identifier, passed to F-e33c4bc19e07, and followed by header-extension advancement. Dispatch uses the resulting property fields.

| Type | Processing |
|---|---|
| `1` | F-8ab5c870dc24 targets object regions `0xCC` and `0x124` |
| `2` | The same dependency targets `0x128` and `0x180`, with a different selector |
| `0x32` | Read scratch and populate the temporary descriptor |
| `0x33` | Read scratch and invoke F-a242cab21a3e on a descriptor subregion |
| `0x34`, `0x35` | Set the respective deferred marker and skip payload |
| `0x36` | Read and evaluate eight-byte references |
| Other | Skip payload |

For type `0x32`, the function requests clearing of the first `0x48` scratch bytes, then reads the full declared payload length without a visible bound. When enabled, conversion explicitly reverses only the words at scratch offsets `4` and `8`.

Descriptor population preserves an important dependency boundary:

- Scratch bytes `0`, `2`, `1`, and `12`, and the word at `8`, are read before F-5f26c7ef61cd.
- That dependency receives the word at scratch offset `4`; its result becomes another descriptor field.
- Scratch bytes `13` and `14`, and the selector at byte `3`, are read afterward.

Thus those later bytes need not retain their pre-call values. Selector values `1` through `5` select modes `0` through `4` and retain the earlier word from offset `8`. Other selector values choose mode zero and replace that word with `62`.

Type `0x33` does not clear scratch first. Its processing dependency receives scratch, payload length, and an interior descriptor address; nonzero status returns directly.

After either descriptor type, a zero descriptor byte at offset `4` latches a later-application flag. The flag is never cleared by subsequent properties, although subsequent descriptor changes affect the eventual application.

### Eight-byte references

Type `0x36` reads the entire payload into scratch. A nonzero read status returns directly. Exactly the unsigned quotient of payload length divided by eight determines the entry count; trailing bytes are not evaluated.

The conversion flag is reread for every entry. With conversion enabled:

- The entry’s original second word is byte-reversed into its first word.
- Its original first word is byte-reversed into its second word.
- The second argument to F-4665e635ff07 is the byte-reversed original second word with its low byte cleared.

The other arguments include the captured model handle and the entry’s current two words.

Without conversion, that second argument carries state originating from the payload read or preceding reference evaluation rather than a newly computed conversion value. More precisely, it initially contains the read’s auxiliary return component; evaluations supply another auxiliary component, while an accepted-entry branch replaces the carried value with that entry’s post-call first word.

A nonzero low return component means acceptance, not an ordinary error. The function rereads the entry after the call and directly writes its words to object offsets `0x218` and `0x21C`. Later accepted entries make later writes; subsequent unknown calls may change the object again.

### Normalization and descriptor application

For nonzero object mode, F-b3dff379655a fills the two-short descriptor. F-e08598ec6bc5 runs only when the first short is zero or the pair equals `(1, 32)`. It receives object regions `0xCC` and `0x124` and the current context value at `0x40008`. Nonzero status returns directly.

Next, the unsigned 32-bit value currently at object offset `0xC8` is tested. Values above `48` are directly replaced with `7`.

If descriptor application was latched, F-2e9fe3a9f89f receives the object and descriptor, followed by F-dcc2e15850d5 receiving the descriptor. Their results are not inspected; ownership effects are not established.

### Children

Destination caching starts with object field `0x40` and destination index zero.

For each unsigned child index, F-d7be9cfb4000 receives that index and `100`. A zero auxiliary result triggers the polling/status sequence described above. Periodic polling is inferred intent; the auxiliary-result contract is unknown.

The child header undergoes reading, optional F-c9772970ab11 conversion, current-global identifier comparison, header processing, and extension advancement.

A changed destination index resolves through object field `0x40` for zero, or F-088c57c43a4e otherwise. Only nonzero resolution updates the cache. Failed resolution skips total extent minus declared header size.

For a resolved destination, a mutable descriptor contains that destination and its field at `0x24`.

With zero child-kind byte, F-bbbf6c163239 looks up an entity. Failure skips the remaining child extent. Success proceeds as follows:

- Save parent bit 4 at `0x18D`, then clear it.
- Invoke F-faace6df2650.
- A zero result returns `-108` before visible restoration.
- Otherwise restore the saved bit while retaining the other bits currently present.
- A nonzero child flag sets entity bit 2 at `0x14`.
- If entity field `0x58` is zero, write the header value there; if that value is also zero, write the outer fallback instead.

With nonzero child kind, F-20b2b8a377eb receives a descriptor initialized to `0x00780001`. Zero returns `-108`; success sets parent bit 4 at `0x18C`.

The returned child receives a 32-bit header value at `0x14`. Nested properties use ordinary property framing; type `1` invokes F-8ab5c870dc24 with parent region `0xCC` and child region `0x28`. Other types are skipped.

A descriptor field starts at zero. If dependencies make it nonzero, an additional advance by child total extent minus declared header size follows nested processing. This is not established to be merely the unconsumed remainder.

### Deferred revisit

If either marker is set, the function saves the post-child position, repositions to the saved property start, and revisits up to the property count. Initial position-save or reposition failure returns directly.

Deferred headers use the same framing operations, but different failure handling:

- Header-read failure or identifier mismatch exits the loop toward restoration.
- Header-extension advancement failure returns the previously carried status immediately, without final restoration. That status can be zero.
- Other loop exits normally attempt restoration.

Payload branches differ materially:

- **Type `0x34`, length at most `0x40000`:** invoke F-fa21c588278d. A nonzero handler status breaks toward restoration.
- **Other types, including oversized `0x34`:** invoke a skip operation whose distance argument is absent from the supplied representation. A nonzero skip status breaks toward restoration.
- **Type `0x35`, length at most `0x40000`:** read scratch, then explicitly set the value used by the immediate loop-breaking check to zero. A failed payload read skips allocation and table processing but does not itself break the loop. Its status remains in carried state and can affect a later header-extension-failure return.
- **Oversized type `0x35`:** invoke the unresolved-distance skip and carry its result into the next iteration without an immediate nonzero check.

After a successful in-limit `0x35` read, F-beb2daa7838d receives scratch word `1`. Zero skips table installation without a direct error return. Nonzero supplies a destination base.

The copy loop rereads scratch word `1` as its unsigned bound. Entry number \(i\) copies the low 16 bits of the word at scratch byte offset \(16+12i\) to destination offset \(4+8i\), then copies the full word at scratch offset \(20+12i\) to destination offset \(8+8i\).

F-5f26c7ef61cd then receives scratch word `0`. Its low component selects a four-byte object slot starting at `0x544`; its auxiliary component is stored there. No explicit byte conversion, count-versus-length validation, or slot bound is visible. Arithmetic is 32-bit.

Final restoration uses the saved post-child position and branch-dependent auxiliary state. A restoration failure is returned. Successful restoration can mask a prior revisit failure and permit completion.

### Completion

F-fa8fda1c66f2 receives the object. The function then requests clearing of a `0x18`-byte notification record and directly places the object pointer in its first word.

At invocation, it obtains the current callback, model handle, and user argument from context. The event value is read from shared global storage after the notification-clearing call. The callback result is ignored. F-d2390deed86f follows the callback.

## Side effects

Visible effects include stream consumption and repositioning, scratch overwrites, direct object and entity writes, child attachment/construction requests, dependency calls, and callbacks.

Failure may leave partially modified objects, earlier notifications already delivered, altered scratch, and a partially consumed stream. Attachment failure has no visible restoration of the saved parent bit; its actual value may also reflect dependency effects.

No allocation, ownership transfer, release, or cleanup guarantee follows solely from dependency names or call order. The notification record is temporary; retaining its address is not established as safe.

Unknown callees may mutate reachable storage or globals. Reentrancy, concurrency, callback retention, and recovery after malformed input are not established.

## Dependencies

These are visible call roles, not complete contracts.

| Opaque IDs | Role |
|---|---|
| F-ccb28d079bbc; F-a2cc02ba57dc | Read; advance |
| F-cdf60417d657; F-f7e2f4cd400d | Capture position; reposition |
| F-e33c4bc19e07 | Process fixed and declared header sizes |
| F-07e59c307afb; F-43f2fd3f9870; F-c9772970ab11 | Convert object, property, child headers |
| F-c67cb20988a1 | Requested storage clearing |
| F-d85f682beab3; F-474eed775297; F-d7be9cfb4000 | Polling and status operations |
| F-4570bc8c62ec | Obtain fallback child value |
| F-fed763d460a8 | Resolve construction reference |
| F-ba8c583097f9; F-653196d5e64d | Retrieve or construct object |
| F-5f26c7ef61cd | Convert values; auxiliary result used in deferred installation |
| F-8ab5c870dc24; F-a242cab21a3e | Process property payloads |
| F-4665e635ff07 | Evaluate reference entries |
| F-b3dff379655a; F-e08598ec6bc5 | Query descriptor; conditionally normalize |
| F-2e9fe3a9f89f; F-dcc2e15850d5 | Apply and subsequently process descriptor |
| F-088c57c43a4e; F-bbbf6c163239 | Resolve destination; look up entity |
| F-faace6df2650; F-20b2b8a377eb | Attach or construct child |
| F-fa21c588278d; F-beb2daa7838d | Deferred processing; obtain table destination |
| F-fa8fda1c66f2; F-d2390deed86f | Operations before and after callback |

## Acceptance examples

These are conditional static expectations, not executed tests.

1. **Zero objects:** If the outer count remains zero through header processing and subsequent setup, successful framing returns zero without object callbacks. An initially zero count alone is insufficient.

2. **Current identifier:** If an object conversion dependency changes the global expected identifier, comparison uses the changed expectation.

3. **Ordinary read failure:** A nonzero object-header read status returns directly; prior effects are not rolled back.

4. **Converted reference:** For original words `0x11223344` and `0x55667788`, enabled conversion supplies entry words `0x88776655`, `0x44332211`, and second argument `0x88776600`.

5. **Repeated acceptance:** Each accepted reference causes the post-call pair to be written at `0x218` and `0x21C`. The second write remains final only if later operations leave those fields unchanged.

6. **Trailing bytes:** A 17-byte reference payload is read in full but supplies two complete entries.

7. **Clamp boundary:** At the clamp itself, unsigned `49` becomes `7`; `48` is not directly changed.

8. **Attachment failure:** Zero from F-faace6df2650 returns `-108` before the visible saved-bit restoration or completion callback.

9. **Deferred boundary:** Length `0x40000` is eligible for the `0x34` handler; `0x40001` takes the checked skip branch.

10. **Failed deferred `0x35` read:** Allocation and copying are skipped, but the immediate loop-breaking check sees zero. Continuation depends on remaining count and later operations.

11. **Oversized deferred `0x35`:** A nonzero skip result does not immediately stop revisiting; it is carried onward.

12. **Notification timing:** The event value is loaded after notification clearing. With successful completion flow, F-fa8fda1c66f2 precedes callback invocation and F-d2390deed86f follows it.

## Uncertainties

The following remain **documented_only**:

- Numeric framing identifiers and event value, including how globals change.
- Complete application meanings of fields and record types.
- Dependency contracts, ownership, allocation, cleanup, and mutation effects.
- Auxiliary-result semantics not explicitly determined above.
- Deferred skip distances and branch-dependent repositioning arguments.
- Intended deferred-table representation and valid slot indices.
- Safe payload minima and maxima outside visible deferred bounds.
- Behavior after invalid pointers, insufficient storage, arithmetic wraparound, or malformed counts.
- Reentrancy and concurrent mutation guarantees.

These unknowns are not replaced with assumed validation, cleanup, stable globals, or uniform error propagation.

## Evidence

The contract derives from static inspection of the supplied representation. No dependency bodies, implementation access, or runtime tests were available.

Established evidence consists of explicit access widths, offsets, arithmetic, branch conditions, call ordering, direct writes, shared-state reads, and return paths. Application terminology and apparent helper purposes are inferred intent.

The representation reports unresolved type propagation and omitted unreachable regions. Missing arguments and unexplained auxiliary components remain documented uncertainties rather than reconstructed guarantees.
