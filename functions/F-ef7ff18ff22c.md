<!-- Trusted provenance: F-ef7ff18ff22c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ef7ff18ff22c

## Purpose

F-ef7ff18ff22c performs an ordered sequence of indirect calls, computed-address memory accesses, and shared-state updates, followed by unconditional repetition.

No application-level purpose is established. Repeated clearing and recurring field offsets suggest initialization or control-state manipulation, but that is **inferred intent**, not a guarantee. The routine is not established as an allocator, reset service, serializer, or device driver.

Its principal observable outcome is an effect trace, not a returned result. If execution reaches the final repetition and all reached operations complete normally, it does not return.

This contract distinguishes **established static evidence**, **inferred intent**, and unresolved behavior marked **documented_only**.

## Interface

### Explicit inputs

| Position | Represented width | Established use |
|---|---|---|
| First | 32 bits | No explicit body use. |
| Second | 32 bits | No explicit body use. |
| Third | Pointer to a signed 16-bit element, repeatedly converted to a 32-bit integer | Direct write address and numeric seed for other addresses and call arguments. |
| Fourth | 16 bits | Pattern repeatedly written during the opening phase. |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern. These are specification labels.

The absence of explicit uses of the first two arguments does not establish their irrelevance to unresolved effective calling conventions.

### Implicit inputs and shared views

Execution additionally consumes incoming machine-state values, unresolved call results, additional post-call register values, and shared memory.

The following labels distinguish shared-storage roles without assigning application semantics:

| Label | Role and represented consumption |
|---|---|
| **Seed storage** | Three separate 32-bit address-seed reads before an early clearing block. |
| **Reset storage** | A shared view repeatedly assigned zero; exact storage width unresolved. |
| **Working storage** | Two explicit zero assignments and three subsequent, separately timed reads used as 32-bit quantities. |
| **Reset-selector storage** | Three separately timed direct reads, converted or widened for numeric addressing; original width unresolved. |
| **Shared word** | A 32-bit shared value directly read three times. |
| **Supervisor storage** | Receives an unsigned dependency result shifted right by eighteen; exact shared-view extent unresolved. |

These labels do not establish disjoint storage. The supplied representation warns of overlapping shared views. Computed accesses may also alias them.

### Output, ownership, and preconditions

There is no represented return value, status code, output length, or ownership token. No direct allocation, release, or ownership transfer is identified. Dependency-derived addresses are not established as allocated objects or caller-owned buffers.

No validation is visible. Continued execution requires each reached indirect target and each reached read or write address to support the represented operation. Writable storage at P alone is insufficient: destinations also include scaled numeric addresses, dependency-derived addresses, and low addresses including zero.

Alignment, address-space mapping, access permissions, and effective ABI requirements are **documented_only**.

## Behavior

### Arithmetic and access interpretation

Direct memory operations use 8-, 16-, and 32-bit widths. Some dependency results are represented as 64-bit containers split into low and high 32-bit portions.

Scaling applies to numeric addresses. An access at twice P is not an access two bytes beyond P.

Signed shifts, signed multiplication, and pointer–integer conversion prevent a portable overflow interpretation from being established. Where this contract gives arithmetic reductions, they are conditional on a **32-bit machine interpretation** retaining the low 32 bits of address arithmetic. Narrowed stores retain the low sixteen or eight bits. Unsigned right shifts are logical.

Repeated accesses remain distinct events even if destinations or values coincide. Nothing establishes that they may be coalesced.

### Opening calls and writes

Four indirect calls precede the first direct store:

- The first receives twice P and an implicit 32-bit input shifted left by four.
- The second has no represented explicit arguments.
- The third receives twice P in both visible argument positions.
- The fourth has no represented explicit arguments.

An absent explicit argument list does not establish an empty effective ABI interface.

The following eighteen 16-bit writes then occur without intervening calls:

| Order | Destination | Stored pattern |
|---|---|---|
| 1 | Twice P | V |
| 2 | P | Low sixteen bits of an implicit signed 16-bit input shifted left by five |
| 3 | 128 times P | V |
| 4 | 64 times P | The same shifted implicit-input pattern |
| 5–10 | Three pairs: 128 times P, then 64 times P | V, then low sixteen bits of P shifted left by seven |
| 11–18 | Four pairs at those same destinations | Zero, then low sixteen bits of P shifted left by seven |

There is no visible initial read of the 16-bit contents at P.

### Three seed snapshots and clearing

After the opening block, Seed storage is read **three times before any of the following six stores**.

Call the successive observations **S₁**, **S₂**, and **S₃**:

- S₁ is retained for the final four destinations.
- S₂ supplies the destination at 32 times the seed.
- S₃ supplies the first destination, at 64 times the seed.

The six 16-bit zero writes occur in this order:

| Order | Destination |
|---|---|
| 1 | 64 × S₃ |
| 2 | 32 × S₂ |
| 3 | 1,048,576 × S₁ |
| 4 | 524,288 × S₁ |
| 5 | 1,048,576 × S₁ |
| 6 | 524,288 × S₁ |

There are no intervening calls in this read-and-store sequence. Nevertheless, equality of the three independently read values is not established. The first two stores could affect shared storage, but the final four destinations already depend on the earlier S₁ snapshot.

Reset storage is then assigned zero.

### Initial call chains and call-derived halfword updates

Subsequent call groups forward zeros, 32-bit results, shifted results, and low/high portions of represented 64-bit results. One group forwards the same 32-bit result unchanged and shifted left by eight. Results are not checked for success.

Reset storage receives additional zero assignments between call groups. Across the region preceding the long byte-update phase, five explicit zero assignments to this view are visible. Each establishes a value at its own write event only.

A substantial following region forms six principal address bases from high 32-bit result portions shifted left by sixteen. Access forms include 16-bit writes at:

- Twice a base.
- The base itself.
- The base plus its low twenty-four bits shifted right by fourteen.
- 256 times a base.
- That scaled address plus a later dependency result.

The first two groups each contain four halfword stores. Later groups contain two stores before further calls and two afterward. Values include zero, narrowed address shifts, retained halfwords, and a narrowed masked bit field.

Under the conditional 32-bit interpretation, a base formed by shifting left sixteen has sixteen low zero bits. Its low halfword, and the low halfword after further shifts left by eight or ten, are zero. This does **not** make every derived pattern zero: the masked field shifted left by fifteen can produce the halfword pattern 32,768.

Further halfword updates use a masked-and-shifted derivative of the last base, then repeatedly clear the base and large scaled destinations. A later block contains twelve 16-bit zero writes whose destinations reduce to numeric address zero under the represented value flow. These are attempted stores, not null checks.

### Returned-address clearing and first Working-storage zero

A dependency chain produces an address cleared with two 16-bit writes: first at twice the address, then at the address.

Four later call groups consume additional post-call address values:

- Each of the first three groups performs four zero writes, alternating the doubled address and the address.
- The fourth performs one such pair.

The effective convention producing these addresses is unresolved.

Immediately afterward, Working storage receives its **first explicit zero write**. Its represented expression reduces to zero. The long byte-update region follows after further calls.

### Byte-selected updates and direct reset-selector observation

A recurring operation reads an unsigned byte at a computed address plus one, then uses the byte’s numeric value as the base for a byte write seventeen bytes beyond it.

For these unsigned-byte selections, destinations range from 17 through 272. The selector is not shown as a full-width pointer or as an offset within a caller-provided buffer.

The long region interleaves calls with:

- Byte writes of zero, narrowed dependency results, and low bytes of 32-bit memory reads.
- Later byte writes using unsigned values shifted right by twenty-two.
- 32-bit reads and writes at scaled addresses plus twenty.
- Repeated selector reads after calls.

A later clear need not select the earlier destination. Some clear operations also use different selector-address expressions, rather than rereading the identical location.

During this region, Reset-selector storage is **directly read for the first time**. Denote that observation **R₁**. It supplies a zero-byte destination at R₁ + 17 and is retained for later call arguments, including a shift left by two. After intervening calls, a separate unsigned-byte read at 2 × R₁ + 1 selects another zero-byte destination.

That computed byte read is not another direct read of Reset-selector storage. Nor is R₁ established as an unsigned byte merely because many neighboring selectors are bytes.

### Record fragments and first Working-storage snapshot

Later accesses expose layout fragments, not a complete structure:

- Paired byte writes at offsets seventeen and one from a common base, in that order.
- A byte field at offset seventeen assigned 8 and later 5.
- Record-like bases with 32-bit fields at offsets zero and four.
- Call arguments pointing twelve bytes beyond a record-like base.
- A byte field twenty-eight bytes beyond four times a dependency result.

Record sizes, bounds, semantic field names, ownership, and lifetimes remain **documented_only**.

Before the byte field’s 8/5 sequence, Working storage is **read for the first time**, long after its first zero assignment. Denote this captured 32-bit value **W₁**.

The W₁ read follows a computed 32-bit field write and precedes several indirect calls. A later 32-bit store at four times a newly returned value plus twenty receives W₁ shifted left by five. This consumes the retained snapshot, not a fresh Working-storage read.

Neither the earlier zero assignment nor later shared-state changes justify replacing W₁ with zero or with a newer observation.

### Three direct Shared-word reads

Shared word is read directly at three distinct times:

1. After the record-like byte at offset seventeen is assigned 8, the first 32-bit observation supplies a call argument.
2. After intervening calls and assignment of 5 to that byte field, a second direct observation supplies another call argument.
3. Much later, after additional calls and memory updates, a third direct observation supplies a 32-bit store at eight times a dependency result plus twenty.

The first two reads are separated by five indirect calls. No preservation guarantee connects any pair of observations.

A later **computed-address read** is separate from all three direct shared reads. Let **Z** be the dependency result used for the third observation’s destination, and let **K** be its low thirty bits shifted right by twenty. After intervening calls, a 32-bit read at K + 68 supplies a store at four times another dependency result plus twenty.

K ranges from 0 through 1,023. The computed read therefore ranges over numeric starting addresses 68 through 1,091 under the conditional interpretation. Even when K is zero and this address coincides with Shared word, the access remains a separate, later read.

### Second Working-storage zero and later snapshots

After further record-based updates and calls, Working storage receives its **second explicit zero write**.

The subsequent ordering preserves three independent observations:

1. Several calls occur.
2. A dependency-derived destination receives a 32-bit zero store.
3. Working storage is read again, producing **W₂**.
4. Further calls occur.
5. Reset-selector storage is independently read, producing **R₂**; a byte at R₂ + 17 receives the low eight bits of W₂.
6. Further calls consume W₂-derived arguments, including shifts left by two and logically right by six.
7. Reset-selector storage is independently read again, producing **R₃**; a byte at R₃ + 17 receives the low eight bits of W₂ logically shifted right by twenty-two.
8. More calls occur.
9. A 32-bit value, **A**, is read at 64 × R₃.
10. A 32-bit store at 4 × A + 20 receives A.
11. Working storage is independently read a third time, producing **W₃**; its value scaled by 33,554,432 is retained as an address base.
12. More calls occur.
13. A 32-bit store at 33,554,432 × W₃ + 20 receives A.

R₂ and R₃ select separate byte-write destinations; their equality is not established. The later scaled read uses captured R₃ after calls, not a fourth direct reset-selector observation.

W₂ is read after both calls and a computed-address store, so even its proximity to the second zero assignment does not establish zero. W₃ is read after another computed store that may alias Working storage. W₁, W₂, and W₃ must remain distinct snapshots.

### Supervisor update and final repetition

A later unsigned 32-bit dependency result is shifted right by eighteen and written to Supervisor storage. The reduced value lies between 0 and 16,383. A subsequent logical shift of that retained value right by nineteen is zero; this does not establish that Supervisor storage remains unchanged.

After more field updates, an unsigned byte is read at numeric address one. A dependency result shifted left by two is narrowed to a byte and written at the selected value plus seventeen.

Each final-loop iteration contains:

- Five indirect calls.
- A fresh unsigned-byte read at address one and a selected byte write.
- Five further indirect calls.

For the first iteration’s middle write, the stored byte is the low eight bits of the retained initial shifted value logically shifted right by twenty-two. The retained value supplying this pattern is then explicitly set to zero, so subsequent iterations write zero at this particular event.

A separate value used by the next iteration’s calls is refreshed from a dependency result shifted left by two. The freshly observed selector is also retained for a later call argument. The loop is therefore not merely a constant call sequence.

There is no visible exit condition.

## Side effects

Direct effects comprise ordered halfword clearing and pattern writes, selector-byte reads, selected byte writes, computed 32-bit field accesses, and shared-storage updates.

Intermediate states and repeated stores may be observable. No atomicity, synchronization, rollback, idempotence, reentrancy, or thread-safety guarantee is established.

Direct shared reads remain observable events even where view widths or overlap are unresolved. A computed store may change a later shared observation; a dependency may change shared memory or selector storage between accesses.

Faults, nonlocal transfers, and dependency nontermination may prevent later events. No graceful error return or recovery branch is specified.

## Dependencies

F-ef7ff18ff22c is the only supplied opaque function identity. No opaque IDs are available for the indirect dependencies; their identities and contracts remain **documented_only** rather than being assigned invented helper identities.

Calls receive zeros, scaled addresses, shifted values, split result portions, record-interior addresses, retained snapshots, and unresolved post-call state.

No dependency is assumed to preserve globals, memory, selector bytes, undocumented registers, or ownership. Similar target expressions do not establish equivalent contracts.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Opening order and final values.** If the opening destinations are distinct ordinary memory and the block completes without external writes, 128 × P ends at zero, while 64 × P ends at the low sixteen bits of P shifted left by seven. The preceding repeated writes still belong to the trace.

2. **Aliased opening destinations.** With P equal to zero under wrapped arithmetic, all eighteen opening stores target zero. The last stores zero there; none is skipped.

3. **Different seed observations.** If S₁ = 1, S₂ = 2, and S₃ = 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Reusing one observation for every destination violates the represented read dependencies.

4. **Unsigned byte selection.** A selector byte of 255 chooses address 272, not address sixteen. This range guarantee does not automatically apply to direct Reset-selector observations.

5. **Independent Working snapshots.** If W₁ = 3, its later shifted store receives 96. If W₂ = 4,194,305, its two selected byte patterns are both 1. W₃ remains independently observed and supplies its own scaled address.

6. **Independent reset-selector observations.** If R₂ = 40 and R₃ = 70, the W₂-derived writes target 57 and 87. After additional calls, the scaled 32-bit read starts at 4,480, using R₃ rather than R₂ or a fresh shared read.

7. **Shared-word changes.** If the three direct Shared-word observations are 10, 20, and 30, those respective call arguments and the later store consume those values. A subsequent read at K + 68 independently consumes the contents present at its own read event.

8. **Aliasing after zero.** If a computed store changes Working storage after its second explicit zero assignment but before W₂ is read, W₂ consumes the changed contents. The zero assignment does not override subsequent effects.

9. **Unbounded continuation.** If the final loop is reached and every operation completes normally, execution continues indefinitely. Its middle byte-store pattern becomes zero after the first iteration, but its destination can continue changing.

10. **Invalid access.** An unwritable reached destination has no specified graceful failure result. Subsequent effects are not guaranteed.

## Uncertainties

The following remain **documented_only**:

- Application purpose and valid execution environment.
- Accuracy of implicit inputs, effective ABI, and post-call register interpretation.
- Exact signed overflow, shift, and address-conversion semantics.
- Endianness, alignment, and memory-mapped access requirements.
- Exact widths and overlap of unresolved shared views.
- Dependency identities, effects, and termination.
- Ownership, bounds, and lifetimes of derived storage.
- Whether low addresses are valid memory, device locations, aliases, or invalid accesses.
- Fault handling and nonlocal control transfer.
- Completeness of control flow after omitted unreachable regions.

These uncertainties do not erase visible read events or justify assuming preservation across calls.

## Evidence

**Established static evidence:** represented input widths; ordered direct memory accesses; three Seed-storage reads; two Working-storage zero writes and three later reads; three direct Reset-selector observations; three direct Shared-word reads and the separate computed read at offset sixty-eight; unresolved indirect calls; result splitting; narrowing; and unconditional final repetition.

**Inferred intent:** initialization-like clearing and control-state manipulation only.

**Evidence limits:** the supplied representation includes warnings about removed unreachable regions and overlapping shared symbols. Those warnings constrain completeness and layout conclusions without supplying missing behavior.

No runtime tests, execution traces, dependency inspections, or implementation-access verification have been performed.
