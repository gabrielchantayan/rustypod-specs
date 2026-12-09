<!-- Trusted provenance: F-7fee8c5f7f09; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-7fee8c5f7f09

## Purpose

F-7fee8c5f7f09 accepts four explicit words, invokes a long ordered chain of indirect dependencies, transforms dependency results, mutates computed-address and fixed-address storage, and finishes with an unresolved indirect dispatch.

The supplied static representation does not establish an application-level purpose. In particular, recurring offsets and character-like constants do not establish text formatting, object initialization, list management, or a protocol.

This contract distinguishes:

- **Established static evidence:** represented calls, value relationships, memory accesses, and their ordering.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **documented_only:** behavior that remains unresolved.

All behavioral requirements are conditional on the supplied representation accurately describing execution. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | Forwarded unchanged as the first dependency’s explicit argument. |
| Second argument | 32 bits | No explicit use shown. |
| Third argument | 32 bits | No explicit use shown. |
| Fourth argument | Signed 32 bits | Shifted left by 15, then that intermediate left by 9, for an early dependency argument. |

Absence of an explicit use does not establish that an argument is irrelevant to the actual ABI. Dependencies may observe machine state omitted from their displayed interfaces.

### Implicit inputs and output

Execution also depends on an incoming return-link value, code-location-derived call targets, primary and secondary dependency results, computed-address memory, and fixed-address storage.

The represented interface has no explicit return value. Observable results are dependency invocations, memory accesses and mutations, and final dispatch. A return follows that dispatch in the representation; completion requires all preceding operations and the final dependency to return normally.

### Preconditions

Normal completion requires executable dependency targets and accessible storage at every reached address, including low addresses, byte-derived addresses, and potentially unaligned multi-byte locations.

No visible validation rejects null, wrapped, low-valued, or misaligned addresses. No buffer length, allocation extent, ownership transfer, or validated object layout is established.

## Behavior

### Dependency processing

The first call targets an address derived from the incoming return-link value plus 0xffe and receives the first argument unchanged.

A long, visibly straight-line call sequence follows. Most targets similarly combine retained code-location values with displacement 0xffe. This is not evidence of a caller-supplied callback table.

Explicit dependency arguments include shifted 32-bit results, separate low and high words of 64-bit results, masks, repeated arguments, zeros, and secondary machine results whose producing interfaces are incomplete. Calls without explicit arguments or with unused primary results remain part of the represented behavior. Their effects cannot be discarded as irrelevant.

No ordinary branch or loop is represented before the final dispatch. Dependencies may nevertheless branch internally, mutate memory, fail, or not return.

### Width and arithmetic rules

Byte, halfword, and word accesses represent 8, 16, and 32 bits respectively. Represented double-word dependency results contain 64 bits.

The processing extracts low fields using masks including 0xffffff, 0x3fffff, 0x1fffff, 0xfffff, 0x7ffff, 0x3ffff, 0x1ffff, 0xffff, 0x7fff, 0x3fff, 0x1fff, 0xfff, and 0x7ff. These select 24, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, and 11 bits.

Unsigned 64-bit right shifts by 34, 36, and 44 select the high word shifted logically right by 2, 4, and 12. They are not signed high-word shifts. Masking an already shifted or narrowed value must not be replaced by masking the original value without establishing equivalence.

Explicit zero intermediates remain zero under fixed-width bit-vector interpretation. This says nothing about unrepresented machine arguments.

Under that interpretation, the fourth argument’s combined 24-bit left displacement retains only its original low eight bits. Signed-shift and signed-overflow semantics are not independently established. Likewise, scaling and address additions are represented through 32-bit intermediates, not unbounded integers. A modulo-2³² interpretation is conditional, not an established portable signed-arithmetic guarantee.

### Initial direct-access boundary

The following descriptive labels identify retained values, not objects or allocation boundaries:

- **Result words:** low and high words of the last 64-bit dependency result before direct accesses.
- **Shifted base:** an earlier dependency result scaled by 2²⁵.
- **Byte-linked base:** another retained dependency-derived value shifted left by 25.
- **Compact field:** an earlier result shifted left by eight, masked with 0x7fff, then shifted logically right by six.
- **Compact base:** twice the compact field.
- **Payload word:** a retained dependency result shifted left by eight.

The initial access ordering is:

| Stage | Represented accesses |
|---|---|
| Initial links | Store the byte-linked base as a word at the high result word plus 0x14; store the high result word’s low byte at byte-linked base plus 9. |
| Scaled link | Store the shifted base as a word at 256 times the low result word plus 0x54; overwrite the preceding byte destination with the byte-linked base’s low byte. |
| Zeroing and widening | Zero the word at shifted base plus 0x14; read an unsigned byte at shifted base plus 5; zero the word at compact base plus 0x14; write the retained byte, zero-extended, as a word at shifted base plus 0x34. |
| Readback | Read the word at shifted base plus 0x14; zero compact base plus 0x14 again; perform two byte stores of the readback value at compact base plus 0x15. |

**Under ordinary stable byte-addressable memory, the readback is zero even if the compact-base zero store overlaps it.** Such overlap can only replace bytes with zero. The widened store at shifted base plus 0x34 is distinct from the word at shifted base plus 0x14 under ordinary address arithmetic.

No non-aliasing assumption between these two zeroed words is needed. Device semantics, externally changing memory, faults, or a nonordinary address mapping remain unresolved.

### Early fixed-address accesses and retained state

After the two compact-base byte stores, storage at **0x5** is read and its value converted to unsigned 32 bits. That converted value is retained as a base; later changes to storage at 0x5 do not refresh it. Its original storage width and signedness are unavailable, so this must not be described as a proven unsigned-byte load.

A byte-valued assignment of the compact base’s low byte to **0x1** follows. Computed stores then place the compact field’s low byte at the retained base plus 0x15, place the payload’s low byte at shifted base plus 0x11, and store the payload at the earlier readback plus 0x54. The byte at shifted base plus 0x11 is subsequently cleared.

Consequently, under the stable-memory zero-readback condition, the payload word store targets **0x54**. It is distinct in sequence from the later explicit fixed-address assignment at that address.

The word at the retained base plus 0x54 is loaded into a **root snapshot** before that location is overwritten with the earlier readback. A compact-base word store and further indirect linking operations follow, including:

- A word load through shifted base plus 0x74.
- A store through that loaded address plus 0x54.
- Word reads through compact base plus 0x74 feeding another indirect store.
- Repeated root-snapshot self-stores at offset 0x24 and byte stores through the shifted-base-derived link.

After these computed accesses, a dependency-derived scaled word is stored at compact base plus 0x14. An explicit fixed-address assignment at **0x54** then supplies the root snapshot shifted left by one. Subsequent stores replace compact base plus 0x14 with the root snapshot twice. Two byte stores at compact base plus 0x15 supply the low byte of four times the root snapshot; only then does a byte-valued assignment at **0x15** supply the compact base’s low byte.

The declaration context does not establish the storage widths of the named globals at 0x1, 0x15, or the explicit assignment at 0x54. The byte-valued or word-valued description identifies the supplied value, not an invented declaration width. The computed payload store at 0x54 is explicitly word-sized.

### Mixed-width linking and constants

The following region uses the retained root snapshot and values loaded through offsets 4, 0x14, 0x44, 0x64, and 0x74. It combines repeated word stores, byte stores, and byte-dependent addressing.

An unsigned byte loaded at one computed base plus 5 becomes the base for a word read at offset 0x74. A later byte load at the same offset is a separate access, not reuse of the earlier byte. Intervening stores may affect it.

For describing the later region:

- **Link word:** the word obtained from the later byte-derived offset-0x74 read.
- **Doubled link:** twice the link word.
- **Marker base:** four times the link word.
- **Adjusted scale:** four times the root snapshot, reduced by 0x96.
- **Work base:** four times the adjusted scale.

The constant 0x3a is written through an 8-bit access at the marker base, a 16-bit access at eight times the link word, and a 32-bit access at marker base plus 0x20.

At work base plus 0x20, word stores supply 0x20, then 0x2f, then the zero-extended byte read at work base plus 4, then 0x20 again. These intermediate writes and the read remain part of the represented trace.

### Repeated-store region and global snapshot

After that constant-store sequence, a global word represented at **0x087fbbbc** is loaded once into a **repetition-base snapshot**. A fixed-address assignment at **0x60** supplies 0x20 next, before the repeated computed stores begin. The width of the named storage assignment at 0x60 is not recoverable from the supplied declarations.

The first repeated group is preceded by a word store of the marker base at eight times the root snapshot plus 0x54. The group then writes:

- The work base’s low byte at repetition-base snapshot plus 0x19.
- The repetition-base snapshot’s low byte at work base plus 0x11.
- Eight times the root snapshot at repetition-base snapshot plus 0x34.

Subsequent represented groups use eight times the adjusted scale instead of eight times the root snapshot. Each is preceded by the corresponding marker-base word store at that scaled address plus 0x54, followed by the two byte stores and the offset-0x34 word store.

These are repeated accesses using retained values, not established array traversal. The repetition-base global is not reloaded between groups. Even if computed stores overwrite its backing storage, the retained snapshot remains the base used by this region.

### Final fixed-address and computed-address interaction

The final region distinguishes retained words from later global rereads.

A word is loaded at **0xa9** and retained. Next, the word at marker base plus 0x74 is retained. A byte-valued write at **0x3a** supplies the low-byte result of eight times the adjusted scale plus 0x30.

Words at doubled link plus 0x14 and work base plus 4 are then retained. Before the assignment to 0x67, computed accesses:

- Write the work base’s low byte at doubled link plus 0x0d.
- Write 0x6c at work base plus 8.
- Write the repetition-base snapshot’s low byte at work base plus 0x0d and plus 9.
- Store the doubled link as a word at doubled link plus 0x54.

A byte-valued assignment at **0x67** supplies the retained 0xa9 word’s low byte. The word at doubled link plus 0x44 is loaded next. Storage at **0x67 is then read**, and that value is assigned to **0x21**.

The following computed accesses intervene before the next 0x67 read:

- The newly loaded link’s low byte is stored at work base plus 0x10.
- That link is stored as a word at repetition-base snapshot plus 0x54.
- A shifted-byte result is stored at doubled link plus 1.
- The word at repetition-base snapshot plus 0x54 is replaced with the work base.
- A word is read at work base plus 0x40.
- The retained work-base-plus-4 word is stored at repetition-base snapshot plus 0x74.
- The newly read offset-0x40 word is stored at work base plus 0x10.
- The doubled link is stored at repetition-base snapshot plus 0x44.

The shifted-byte result uses a represented signed word right shift whose count is the work base’s low eight bits. Counts outside the word width and native signed-shift semantics are documented_only.

Storage at **0x67 is read again** for a byte store at work base plus 9. A byte store at doubled link plus 9 and a word store of the retained 0xa9 snapshot at work base plus 0x44 intervene before a word load at work base plus 0x54. Storage at **0x67 is then read once more** for another byte store at work base plus 9.

These later reads must not be replaced with the original 0xa9 snapshot’s low byte. Intervening computed stores may alias 0x67. Conversely, the word subsequently stored at work base plus 0x44 uses the retained 0xa9 snapshot, not a reload.

The assignments at 0x3a, 0x67, and 0x21 carry byte-valued data. Their exact named-global access widths are not independently recoverable from the missing declaration context.

### Completion and dispatch

Further computed accesses use the retained marker-base-plus-0x74 word, the retained doubled-link-plus-0x14 word, and new loads. They include:

- Byte writes through offsets 0x0d, 0x11, and 9.
- A word restoration at doubled link plus 0x54 using its earlier offset-0x14 snapshot.
- A 16-bit store of 0x65 at twice a newly loaded word.
- A word store of decimal 100 at an indirect base plus 0x54.
- Later word reads through offsets 0x64 and 0x74.
- A final word store at twice the newly retained offset-0x64 value.

The final indirect dependency receives four explicit words, in order:

1. 0x72.
2. The late word loaded through offset 0x64.
3. The earlier retained word from doubled link plus 0x14.
4. The late word loaded through offset 0x74.

Its argument meanings and return behavior are unresolved.

## Side effects

The direct-access suffix mutates computed memory and fixed-address storage. Overlap must be considered across all views; fixed-address globals are not independent logical variables merely because they have separate labels.

Retained snapshots do not change when their source storage changes. Later explicit reads, particularly those at 0x67, observe storage again and may differ because of aliasing or external changes.

No transaction, rollback, bounds checking, explicit error status, diagnostic, or cleanup path is represented. A failing access or nonreturning dependency can leave earlier effects visible.

No allocation or release contract is established. Accessed memory may be borrowed, shared, persistent, owned elsewhere, or device-backed. Unknown dependencies receive no guarantee of memory preservation, global preservation, ownership, or release behavior.

## Dependencies

No resolved dependency identities beyond F-7fee8c5f7f09 are supplied.

| Opaque reference | Role | Established interface | Status |
|---|---|---|---|
| F-U001 | Incoming-link-derived first call | First explicit argument forwarded unchanged | Target implementation documented_only |
| F-U002 | Subsequent code-location-derived calls, collectively | Ordered calls with width-sensitive argument relationships | Individual identities and behavior documented_only |
| F-U003 | Final indirect dispatch | Four explicit words listed above | Target and completion behavior documented_only |

F-U002 is a documentation grouping, not a claim that its calls share a target. No dependency is assumed pure, optional, normally returning, or responsible for acquiring or releasing memory.

## Acceptance examples

These are conditional static obligations, not executed tests.

### Entry forwarding and shifts

With a valid F-U001 target, first argument 0x12345678 is forwarded as 0x12345678.

Under 32-bit bit-vector semantics, fourth arguments 1 and 0x101 both yield 0x01000000 after the combined early shifts. This does not establish whole-invocation equivalence.

For a 64-bit result whose high word is 0x80000000, unsigned right shift by 34 and narrowing produces 0x20000000.

### Overlapping zero stores

In stable ordinary memory, if compact base plus 0x14 overlaps any bytes of shifted base plus 0x14, the initial readback still yields zero. Replacing uncertainty about device or externally changing memory with a blanket non-aliasing requirement is incorrect.

Under the same condition, the subsequent payload store indexed by that readback targets 0x54.

### Snapshot versus reread

If storage at 0x5 converts to a base value of 0x200, later operations using that retained base remain based on 0x200 even if storage at 0x5 changes.

If the retained 0xa9 word is 0x123456ab, the value supplied to the 0x67 assignment is 0xab. If intervening computed writes subsequently change storage at 0x67, later reads for work-base-plus-9 stores use those later contents. The separate word store using the retained 0xa9 snapshot still supplies 0x123456ab.

### Access widths and partial progress

An unsigned byte 0xfe widened into a word supplies 254. A byte access supplied from 0x123456ab carries 0xab.

For device-backed destinations, collapsing the 0x20, 0x2f, widened-byte, 0x20 sequence into one final store does not preserve the represented trace.

If an indirect read faults after prior stores complete, acceptance must not require rollback or a returned error code unsupported by the evidence.

## Uncertainties

The following remain documented_only:

- Application-level purpose and semantic object layouts.
- Exact ABI, secondary-result channels, and implicitly live arguments.
- Individual dependency identities and implementations.
- Reliability of the represented function boundary and straight-line control flow.
- Signed overflow, signed shifts, out-of-range shift counts, and native address wrapping.
- Missing declaration widths and signedness for named global storage, including the source at 0x5.
- Endianness, alignment rules, memory mapping, device semantics, concurrency, and fault handling.
- Allocation extents, ownership, lifetimes, and alias relationships.
- Runtime significance of repeated writes.
- Whether final dispatch returns or permanently transfers control.

These limitations do not justify deleting represented accesses or replacing the function with a conventional high-level algorithm.

## Evidence

The supplied static representation establishes four explicit 32-bit inputs, first-argument forwarding, an ordered indirect-call chain, width-sensitive result transformations, mixed-width direct memory accesses, fixed-address interactions, retained snapshots, repeated stores, and a four-word final dispatch.

The zero-readback conclusion follows from the represented zero stores under the explicitly stated stable ordinary-memory condition. Later-read uncertainty at 0x67 follows from its separate accesses and intervening computed stores.

No dependency implementations, global declaration context, architecture specification, independent execution trace, or runtime results were supplied. No tools or runtime tests were used. Inferred intent is not an acceptance requirement; unresolved behavior remains documented_only.
