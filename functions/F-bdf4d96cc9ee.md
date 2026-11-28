<!-- Trusted provenance: F-bdf4d96cc9ee; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bdf4d96cc9ee

## Purpose

Dispatch a request associated with the current execution entity, change request and shared-resource state, conditionally invoke completion processing, and invoke final processing.

Established behavior covers signal entries, linked messages, circular queues, recursive ownership objects, timer-like records, entity state and scheduling links, shared words, and an input-selected call. These resource names describe inferred intent; the accesses and transitions below define the contract.

This is not a validating interface. Valid pointers, alignment, table extents, payload storage, terminated arrays, and consistent links are generally preconditions. No general recovery for violations is established.

## Interface

### Arguments and outputs

The interface has four 32-bit arguments:

- **Argument 1:** outer-object address. Its word at byte offset `+4` supplies the request address.
- **Arguments 2 and 3:** no explicit use is established.
- **Argument 4:** forwarded by operation `0x1B`.

Normal return is the 32-bit value zero, independently of request status. Dependencies may not return.

`R[n]` denotes the request’s 32-bit word at byte offset `4n`. Initially, `R[0]` selects the operation. `R[1]` commonly receives status but is an input for some operations. Outputs also appear in other request words and shared storage. Unmentioned storage has no explicit write by this function, subject to aliasing and dependency effects.

### Widths and layouts

Pointers and ordinary fields are 32 bits. Explicit byte and 16-bit accesses are distinguished below. Signal entries distinguish zero, `0xFFFFFFFF`, and other values.

| Structure | Established byte offsets |
|---|---|
| Scheduler | Flag byte `+1`; current entity `+4`; pending head `+8`; time `+12`; configurable word `+16` |
| Entity, 52-byte stride | Next/backlink `+0/+4`; associated record `+8`; initial-context word `+12`; outer/context pointer `+16`; storage base/size `+20/+24`; state `+28`; identifier `+32`; priority `+36`; bytes `+40/+41`; user word `+44` |
| Message queue, 20-byte stride | Message head `+0`; waiter head `+4`; association `+12`; counter `+16` |
| Message node | Next `+0`; submitting identifier `+4`; effective priority `+8`; submitted value `+12` |
| Circular queue, 52-byte stride | Storage `+0`; width `+4`; capacity `+8`; last-write index `+12`; occupancy `+16`; waiter head `+20`; associations `+28/+32/+36/+40`; insertion count `+44`; high-water mark `+48` |
| Ownership object, 32-byte stride | Owner `+0`; 16-bit recursion count `+4`; waiter head `+8`; saved priority `+16`; mode `+20`; attempts/contentions `+24/+28` |
| Timer-like record | Next `+0`; delay/deadline `+8`; repeat `+12`; owner identifier `+16`; state `+20`; kind `+24`; resource identifier `+28` |
| Control structure | Append/comparison cursors `+8/+12`; reusable-entity head `+16`; reusable-record head `+20` |

Unlisted fields have no established meaning here. Address calculations use the represented 32-bit model. Signed comparisons are identified where material. Overflow, malformed chains, and invalid addresses have no established recovery contract.

## Behavior

### Entry and common completion

Entry captures the scheduler address, reads the request address through Argument 1, reads the current entity, and writes Argument 1 into that entity’s outer/context field. It then captures, in order, the control address, signal-table base, entity-table base, and circular-queue-table base; reads the initial selector; and captures the pending head.

The entry pending-head snapshot supplies linkage in `0x0C` direct delivery, the priority-restoration scheduling branch of `0x0F`, `0x1A`, and `0x1C`. Other pending insertions described below read the shared head at their insertion point. Operation `0x1B` forwards the captured circular-queue base.

Every normally completed dispatch reaches the common tail. A fresh nonzero pending head causes F-U04 to be called with that head. Otherwise, unequal append and comparison cursors cause F-U04 to be called with the append cursor. If those cursors are equal, a nonzero scheduler flag byte causes F-U04 to be called with its zero-extended value. F-U05 then runs unconditionally, followed by return zero.

### Signals

**`0x01` — wait/consume signal `R[2]`.** An all-ones entry causes the current identifier to be registered, current state to become `0x40`, and the scheduler’s current-list head to be removed with successor-backlink repair. Before those changes, nonzero `R[3]` associates record `R[4]` with current, initializes delay, zero repeat, kind 1, signal index, and owner identifier, calls F-7eab33170f6c, and writes status 5. A zero entry instead becomes all ones. Any other entry writes status 1.

**`0x02` / `0x03` — activate/normalize.** Activation changes all ones to zero, reports status 14 for an existing zero, and otherwise appends the signal index through the control cursor, advancing it four bytes. Normalization changes only zero to all ones.

**`0x22` — ordered multi-signal wait.** Traverse the zero-terminated index array at `R[3]`. All-ones entries receive the current identifier. The first different entry stops scanning: zero selects its index into `R[2]` and resets the visited prefix, including the selected entry, to all ones; another value produces no selection. Without selection, current state becomes `0x40` and current is removed from the scheduler head. An empty array also blocks.

**`0x2B` / `0x2C` — batch activation/normalization.** Traverse the zero-terminated array at `R[3]`. Activation changes all ones to zero and appends indices whose entries are otherwise nonzero. Normalization changes only zero entries to all ones.

### Linked messages

**`0x04` — submit to queue `R[3]`.** Node `R[6]` receives effective priority at `+8`, using nonzero `R[5]` or otherwise current priority; `R[2]` at `+12`; and the submitting identifier at `+4`. These writes precede duplicate detection. Finding the same node already linked ends operation-specific work without undoing them.

An initially empty queue with nonzero association calls F-6ad030b1b8cc before waiter inspection. Without a compatible first waiter, F-c2ab8c057440 receives the queue and node. A nonzero waiter-request `R[4]` must equal the identifier freshly obtained through the scheduler’s current entity; zero imposes no identifier comparison.

Direct delivery writes the node into the waiter’s `R[6]`, increments the queue counter, unlinks the waiter, clears state bit `0x20`, and prepends it using a fresh pending head if its state becomes zero. An associated record causes waiter-request status zero to be written before F-f46257aeeddc, followed by clearing the association.

After insertion or delivery, zero `R[7]` makes signal `R[2]` all ones only when that index is nonzero. Nonzero `R[7]` instead registers freshly read current at that signal, replaces its state with `0x40`, and removes it from the scheduler head. Nonzero `R[8]` then initializes associated record `R[9]` with that delay, zero repeat, kind 1, signal index, and identifier; scheduling precedes status 5.

**`0x05` — retrieve from queue `R[3]`.** Zero `R[4]` selects the head; otherwise select the first node whose submitting identifier at `+4` equals `R[4]`. The submitted value at `+12` is not the key. Unlink a selected node without clearing its next field. Success increments the queue counter and, for a nonzero association, makes its signal all ones if the queue is now empty, otherwise zero.

Failure with nonzero `R[7]` replaces current state with `0x20` and calls F-U01 on the waiter-head field. Subsequently, nonzero `R[8]` initializes record `R[9]` with delay, zero repeat, kind 5, queue index, and identifier; scheduling precedes status 5.

Only after these paths and calls does `R[6]` receive the selected node address, or zero on failure.

**`0x1F` — associate.** Store `R[2]` as queue `R[3]`’s association, then make that signal all ones for an empty queue, otherwise zero. Signal index zero is not excluded.

### Circular queues

A28, A32, A36, and A40 name the association fields at those byte offsets. An association-dependent signal write or notification requires a nonzero association, except during explicit configuration. Notification means F-6ad030b1b8cc; its effective arguments are not fully established.

Payload width zero performs no payload access. Widths 1, 2, and 4 use exactly those access widths. Other widths call F-2489d48d501c.

**`0x0C` — insert into queue `R[3]` from `R[4]`.** The selected queue’s **capacity is captured before occupancy is read for the initial full check**. Equality takes the blocking path. Otherwise, `R[1]` is written zero, and **element width is read after that status write**. Occupancy is then inspected again to choose buffered insertion versus direct delivery.

This ordering is part of the contract: a status write aliasing capacity does not change the captured capacity; one aliasing width can affect the subsequently read width.

Buffered insertion applies when occupancy is nonzero or there is no waiter. It increments occupancy, advances the write index, wraps on equality with the **earlier capacity snapshot**, and transfers the payload. Insertion count increases, and the high-water mark rises when the observed occupancy exceeds it.

The subsequent full comparison also uses that same early capacity snapshot, including after a general-width payload-transfer call:

- If observed occupancy equals captured capacity, A40’s signal becomes all ones before notification through A28.
- Otherwise, A40’s signal becomes zero.
- Occupancy is reread. If it is one, A36’s signal becomes all ones before notification through A32.

There is no capacity refresh between the initial check, buffered wrapping, and this full comparison. Dependency changes to occupancy can affect later occupancy observations without replacing the capacity snapshot.

Direct delivery applies to an empty queue with a waiter. Unlink the waiter, clear bit `0x80`, and prepend it using the entry pending-head snapshot if no state remains. Cancel and clear any associated record. Then obtain the waiter request, clear its status, and transfer to its payload destination. Occupancy does not increase. Insertion count increases; notification through A32 precedes reading A40 and making its signal zero.

**`0x0D` — remove into `R[4]`.** Zero occupancy takes the blocking path. Otherwise, write status zero and decrement occupancy. The oldest index is last-write index minus new occupancy, adding capacity once if negative. Capture width and transfer that slot.

A32’s signal becomes all ones if empty, otherwise zero. Empty state additionally notifies through A36 after that signal write. Following transfer and any notification, reread occupancy and capacity to test occupancy against capacity minus one.

With equality and a waiter, unlink it, clear bit `0x80`, conditionally prepend using a fresh pending head, and cancel/clear its record. Increment occupancy and advance/wrap the write index using current capacity. Obtain the waiter request, clear status, and insert its payload using the width captured for removal. Increment insertion count without updating high-water mark. Full occupancy makes A40’s signal all ones before notification through A28; otherwise its signal becomes zero. Occupancy one then notifies through A32 **without** the buffered-insertion A36 signal write. This refill branch does not reach the final A40 notification.

Without refill, equality with capacity minus one and no waiter first makes A28’s signal all ones. All no-refill outcomes then notify through A40 when associated.

**Blocking insertion/removal.** Zero `R[5]` adds no operation-specific work. Otherwise, current state becomes `0x80` and F-U01 receives the waiter-head field. Nonzero `R[6]` initializes associated record `R[7]` with delay, zero repeat, kind 3, queue index, and identifier, then schedules it. There is no explicit status-5 write.

**`0x20` — reset.** Save occupancy, set occupancy zero, and set last-write index to capacity minus one. Notify through A36. Only afterward read capacity and compare it with saved occupancy. Equality enters draining: notify through A40, then capture width. Drain-wrap capacity remains the value read before this second notification.

Drain the waiter chain without a visible capacity stop. Each waiter is unlinked, has bit `0x80` cleared, becomes pending using a fresh head if appropriate, and has its record canceled/cleared. Its request status becomes zero before occupancy/index changes and payload transfer. Increment insertion count, update high-water mark, and notify through A32 when observed occupancy is one. Reset contains no explicit notification-related signal-table writes.

**`0x21` — configure notification.** Queue `R[2]`, signal `R[7]`, selector `R[8]`: selectors 0–3 install A32, A40, A28, A36 respectively. Initialize the signal to all ones respectively for empty, full, not full, or not empty; otherwise zero. No zero-index guard exists. Other selectors do nothing.

**`0x2E` — configure storage.** Install queue `R[2]`’s base, width, and capacity from `R[3..5]` before validating `R[6]`. Accept signed occupancy from zero through signed capacity. Positive occupancy sets occupancy and last-write index to that value and value minus one; zero sets occupancy zero and index capacity minus one. Rejection writes status 8 but retains the configuration writes.

### Ownership objects

**`0x0E` — acquire object `R[2]`.** Increment attempts. Unowned assigns current, stores 16-bit count 1, and writes status zero. Recursive acquisition increments the 16-bit count and writes status 10.

Another owner increments contentions. Zero `R[3]` writes status 9. Otherwise, inheritance occurs only for mode 1 and requester priority signed-less-than owner priority. A zero saved-priority field receives the previous owner priority, even if that priority is zero. Owner priority becomes requester priority. A runnable owner is unlinked and prepended using a fresh pending head; a non-runnable owner calls F-06d1a39fa89d only if its state intersects `0xAA`.

Freshly obtain current, replace its state with 8, and call F-U01 on the waiter head. Nonzero `R[4]` initializes record `R[5]` with delay, zero repeat, kind 4, object index, and identifier; scheduling precedes status 5.

**`0x0F` — release.** Unowned writes status zero; non-owner writes 9. Owner decrements the 16-bit recursion count; a nonzero stored result writes 10.

At zero, mode 1 with nonzero saved priority restores priority only if current priority is signed-lower. If successor priority is also lower than the restored value, remove current from the scheduler head and prepend using the entry pending-head snapshot. Clear saved priority in this mode-1/nonzero-saved branch.

A waiter is unlinked, has bit 8 cleared, conditionally becomes pending using a fresh head, receives ownership, and gets count 1. If associated with a record, its request status is cleared before cancellation and its association afterward. Handoff does not unconditionally write releasing-request status. Without a waiter, clear owner and write status zero.

**`0x26` / `0x27`.** Query writes owner identifier to `R[6]` only when owned. Configuration writes mode from `R[7]` only when unowned; otherwise status 9.

### Timer-like records

**`0x10` / `0x11` — obtain/return.** Acquisition stores F-U02’s low 32-bit result in `R[5]`. Return dereferences `R[5]` without a null check, cancels only state exactly 1, and prepends the record to the reusable chain.

**`0x12`, `0x13`, `0x2D` — shared control.** Capture record address `R[5]`. Only initial `0x12` acquires a missing record. Acquisition failure ends without storing a pointer; success stores it and the freshly read current identifier as owner. Other missing-address cases write an unresolved distinguished status. Initial `0x13` additionally requires owner equality with entry current’s identifier.

Nonzero record state causes cancellation using the captured address. Subsequent routing rereads `R[0]`: `0x13` stops after cancellation, or writes status 3 if no cancellation occurred; `0x12` configures/starts; every other value reconfigures. Changes to `R[5]` do not replace the captured record address.

Configure/start with zero delay and zero repeat updates owner from current and appends `R[2]` without scheduling. With zero delay and nonzero repeat, copy repeat into `R[3]` and append the signal before scheduling. Reconfigure instead copies the record resource identifier into `R[2]`, without those special cases.

Scheduling writes delay, repeat, kind 6, and resource identifier. A zero signal becomes all ones only for zero repeat. Then call F-7eab33170f6c. Existing-record configure/start does not generally rewrite owner.

**`0x14` — entity delay.** `R[1]` selects another entity unless zero or current identifier. Another entity already carrying bit 4 has its record canceled; subsequently observed zero delay clears bit 4 and conditionally makes it pending. Without existing bit 4, another entity requires nonzero delay and state zero, using outer/context pointer minus 32 as record. Current delay requires nonzero `R[2]` and uses record `R[3]`.

Starting associates the record, unlinks runnable state, sets bit 4, initializes delay, zero repeat, kind 0, and selected identifier as owner and resource, then schedules.

**`0x2A`.** State exactly 1 writes deadline minus scheduler time into `R[3]`; otherwise zero. No saturation is established.

### Entity and miscellaneous control

- **`0x15`:** Select entity `R[2]`; unlink if runnable. Context offset is unsigned size-minus-64, logically shifted right three, masked with `0xFFFFFFF7`, then multiplied by eight and added to storage base. Store context pointer. Write context word 15 from initial-context first; word 0 becomes `0x13` for an even initial-context value, otherwise `0x33`. Word 1 receives index; words 2–10, 13, 14 receive index plus unresolved constants; words 11–12 are finally zeroed. Clear both entity bytes, set state zero, and prepend using a fresh pending head.
- **`0x16`:** Zero index writes 11; absent state bit `0x100` writes 12. Otherwise configure priority, optionally storage base/size when `R[4]` is nonzero, and initial-context from `R[6]`; clear record, user word, and both bytes.
- **`0x17`:** Pop a reusable entity and output its identifier in `R[2]`, or zero if empty.
- **`0x18`:** Zero index selects current. Clear bytes; cancel an associated record only at state 1, then clear association. State bit `0x40` triggers saved-request signal cleanup: one signal for selector 1 or an unresolved distinguished selector, otherwise a zero-terminated array. Unlink when state is zero or intersects `0xAA`. Restore configured priority, or 126 above a shared signed threshold; only above-threshold entities join the reusable chain. Set state `0x100`.
- **`0x19`:** An explicit target with nonzero state merely gains bit 1. Otherwise set bit 1 and unlink. Zero selection takes the latter path without a state test.
- **`0x1A`:** Use explicit index, including zero. Clear bit 1 from nonzero state; if state becomes zero, prepend using the entry pending head.
- **`0x1B`:** Normalize `R[3]` to 126 unless its unsigned value is 1–126. Call F-a5e597c7f355 with selected entity, priority, original index, captured circular-queue base, and Argument 4.
- **`0x1C`:** Equal successor priority writes status zero, copies byte `+41` to `+40`, removes current from the scheduler head, and prepends using the entry pending head.
- **`0x1D` / `0x1E`:** Inclusive signed range `R[1]..R[2]`, independently substituting current identifier for zero endpoints. Set-bit skips executing current, unlinks runnable targets, and sets `0x10`. Clear-bit clears `0x10` and conditionally prepends using fresh heads. Reversed ranges do nothing.
- **`0x28` / `0x29`:** Read/write entity user word through `R[7]`; zero index selects current.
- **`0x23`:** Capture scheduler time, write time minus the word addressed by `R[1]` into `R[2]`, then overwrite that addressed word with captured time.
- **`0x24` / `0x25`:** Read/write scheduler `+16` through `R[1]`.
- **`0x30`:** Call F-U03 at address `R[2]` with `R[1]`; store its low 32-bit result in `R[3]`.
- **`0x00`, `0x06–0x0B`, `0x2F`, unmatched selectors:** No dispatch-specific effect; entry and completion still apply.

## Side effects

Writes are immediate, not transactional. Duplicate submission retains metadata changes; rejected storage configuration retains base, width, and capacity changes.

Waiting entities retain access paths to requests, payload addresses, and records. Such storage must remain accessible for subsequent use. No general ownership transfer, reclamation permission, or release guarantee is established.

Dependencies may modify requests, globals, resource fields, or linkage. Later reads observe those changes; captured values remain captured. In particular, `0x0C`’s capacity snapshot precedes the status write and survives payload-transfer calls, whereas its width capture follows the status write. General aliasing caveats do not replace these specific ordering requirements.

## Dependencies

| Opaque ID | Established role |
|---|---|
| F-2489d48d501c | General-width payload transfer |
| F-6ad030b1b8cc | Notification-related call |
| F-06d1a39fa89d | Priority/state adjustment |
| F-f46257aeeddc | Record cancellation-related call |
| F-7eab33170f6c | Record scheduling-related call |
| F-c2ab8c057440 | Message insertion |
| F-a5e597c7f355 | Priority operation |
| F-U01 | Waiter-list operation |
| F-U02 | Record acquisition |
| F-U03 | Input-selected indirect callable |
| F-U04 | Conditional completion processing |
| F-U05 | Unconditional final processing |

F-U identifiers are document-local opaque IDs. Roles do not establish allocation, release, ownership, success, or preservation guarantees.

## Acceptance examples

These are conditional static expectations, not executed tests. Unless stated otherwise, dependencies return without unspecified interfering changes.

1. **Early capacity snapshot with aliasing.** For `0x0C`, suppose `R[1]` aliases selected queue capacity, initially 2, occupancy is 1, and last-write index is 1. Assume the remaining aliased fields and payload storage permit buffered insertion. The full check compares 2 with 1 before status zero overwrites capacity. The write index advances to 2 and wraps to zero using captured capacity 2, not live capacity zero. Resulting occupancy 2 also satisfies the subsequent full comparison against captured 2.
2. **Capacity mutation during transfer.** For general-width buffered insertion with captured capacity 4 and occupancy initially 3, a transfer dependency changing live capacity to 8 does not replace the full-comparison operand. If occupancy remains 4, the full branch still applies: A40’s signal becomes all ones before notification through A28.
3. **Full insertion entry.** Equal initial capacity and occupancy take the blocking path before the success-status write and width read. With blocking disabled, no explicit insertion-status write occurs.
4. **Message selection and output order.** Submission by entity 12 with `R[2]=7` stores 12 at node `+4` and 7 at `+12`. Retrieval filter 12 can match; filter 7 does not match merely because of `+12`. Failed blocking retrieval performs waiter registration and optional scheduling/status 5 before writing zero into `R[6]`.
5. **Notification distinctions.** Buffered insertion reaching occupancy one writes A36’s signal before notifying through A32. Removal-refill reaching one notifies through A32 without that A36 write.
6. **Reset snapshots.** A first reset notification changing capacity affects the saved-occupancy comparison. A second notification changing capacity does not replace the drain-wrap capacity captured before it.
7. **Selector reread.** Cancellation entered under `0x13` may change `R[0]` to `0x12`; subsequent routing then configures/starts rather than necessarily stopping.
8. **Widths and partial updates.** Width-zero buffered insertion changes bookkeeping without payload access. Rejected initial occupancy retains newly installed storage configuration.
9. **Ownership boundaries.** Recursive acquisition at count `0xFFFF` stores zero and writes status 10. Mode-1 contention with requester priority −1 and owner priority 0 satisfies the signed inheritance comparison. An unowned owner query leaves `R[6]` unchanged.
10. **Unsupported operation.** Entry still updates the current entity’s outer/context pointer, and common completion still runs.

## Uncertainties

The following remain **documented_only**:

- Dependency implementations, failure behavior, incompletely represented effective arguments, ownership, release behavior, and shared-state mutations.
- Effective general-width transfer lengths at removal and reset-drain call sites where an explicit length argument is absent.
- The distinguished record-error status, second retirement selector, and context initialization constants.
- Invalid-pointer behavior, signed-overflow consequences, malformed links, unterminated arrays, excessive drain waiters, and recursion-count misuse.
- External serialization, reentrancy, interrupt masking, and scheduling outcomes beyond explicit accesses and link writes.

The represented widths and expressions do not establish a portable language-level overflow contract.

## Evidence

Established evidence is limited to the supplied static function representation and dependency mapping: field offsets, access widths, branch conditions, snapshots, subsequent reads, writes, and call order.

For `0x0C`, that evidence specifically establishes capacity capture before the initial occupancy comparison, status zero only after the non-full decision, width capture after status zero, and reuse of the original capacity for buffered wrapping and the post-transfer full comparison.

Resource terminology and scheduling purpose are inferred intent. Dependency implementations and independent ABI evidence were not supplied. **No runtime tests have been performed.**
