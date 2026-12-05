<!-- Trusted provenance: F-ce5cd2e8de12; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ce5cd2e8de12

## Purpose

F-ce5cd2e8de12 performs an ordered sequence of indirect calls, memory reads, and memory writes, followed by an unconditional repeating call-and-write cycle. No normal return is visible.

The established behavior is low-level state manipulation involving 8-, 16-, and 32-bit accesses, arithmetically constructed addresses, shared storage, and dependency-produced values. An application-level purpose is not established.

**Inferred intent:** the clearing and repeated publication of shifted values may represent initialization followed by continuous processing. This interpretation is not an acceptance requirement. Device-register semantics, reset semantics, and conventional object layouts remain unknown.

This contract describes the supplied static representation. It does not establish that every represented operation is reachable or valid on the actual platform.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the visible body |
| Second | Opaque 32-bit value | No explicit use in the visible body |
| Third | Pointer to a signed 16-bit quantity, with a represented 32-bit address | Numeric address construction and direct 16-bit writes |
| Fourth | Opaque 16-bit value | Initial repeated 16-bit stores |

Let **P** denote the third argument’s numeric address and **V** the fourth argument’s 16-bit pattern. These are contract notation, not implementation identifiers.

Expressions such as 64P and 128P multiply the numeric address. They do not describe element offsets within an array.

The apparent non-use of the first two arguments does not prove that they are absent from the original machine interface.

### Additional entry context

Execution also depends on:

- A register-derived 32-bit quantity shifted left by four for the first call.
- A register-derived signed 16-bit quantity shifted left by five for early stores.
- Entry link-register state used to construct the first call target.
- Shared storage and computed-address memory reads.
- Dependency results, including paired 32-bit components and secondary register outputs.

The four explicit arguments are therefore insufficient to reproduce execution.

### Outputs, ownership, and preconditions

There is no established return value or normal completion path. Reaching the terminal loop requires every preceding call and access to complete.

Progress requires compatible executable call targets and valid reached memory accesses. No address validation, alignment repair, bounds check, or null rejection is visible.

The third argument’s storage is written. No release or ownership transfer is established. Its type does not establish a writable extent covering the multiplied addresses.

## Behavior

### Width and address interpretation

The representation uses 32-bit integer/address intermediates, 8- and 16-bit narrowing stores, 32-bit word accesses, and some 64-bit dependency results split into low and high 32-bit components.

Where formulas below use target-width arithmetic, they mean the apparent 32-bit bit-vector interpretation: products, additions, and left shifts retain their low 32 bits; stores retain their destination width. This is not a claim that every displayed signed operation has portable overflow semantics. Exact instruction-level behavior is **documented_only**.

Unsigned right shifts are logical. Byte reads explicitly represented as unsigned produce values from 0 through 255. This range does **not** extend to shared symbols whose declaration widths are unavailable.

Byte order, alignment requirements, atomicity, and volatile semantics are not established.

### Opening calls and initial stores

Four indirect calls precede the first direct store:

- The first receives 2P and the entry-context quantity shifted left by four.
- The second has no explicit arguments.
- The third receives 2P and the previously calculated 2P.
- The fourth has no explicit arguments.

Their actual machine-level inputs may exceed the displayed argument lists.

The subsequent 16-bit store trace is:

| Order | Destination | Value |
|---|---|---|
| 1 | 2P | V |
| 2 | P | Low 16 bits of the signed entry-context quantity shifted left by five |
| 3–4 | 128P, then 64P | V, then the same shifted entry-context quantity |
| Next three pairs | 128P, then 64P | V, then low 16 bits of P shifted left by seven |
| Final four pairs | 128P, then 64P | Zero, then low 16 bits of P shifted left by seven |

These are individual ordered stores. Aliasing between destinations is permitted by the representation; repeated stores must not be replaced with a final-memory snapshot.

### Three observations before shared-derived clearing

A shared 32-bit source is read **three separate times before the first clearing store**. Let its observations, in read order, be **A**, **B**, and **C**.

- A supplies four later large-scale destinations.
- B supplies the destination scaled by 32.
- C supplies the first destination, scaled by 64.

The ordered 16-bit zero stores are therefore:

| Store | Destination |
|---|---|
| 1 | 64C |
| 2 | 32B |
| 3 | 1,048,576A |
| 4 | 524,288A |
| 5 | 1,048,576A |
| 6 | 524,288A |

No intervening call is visible among these three reads, but their equality still requires a storage-stability assumption. The representation does not justify replacing them with one observation.

A separate shared location is then cleared. It is cleared again at later phase boundaries. Its declaration and name do not establish hardware-reset behavior.

### Dependency-produced halfword destinations

The next phase interleaves indirect calls with 16-bit stores. Paired dependency results supply high 32-bit components, which are shifted left by 16 to form successive address bases.

For each such base **H**, its low 16 bits are zero. Consequently, 16-bit stores of H or H shifted further left by two, eight, or ten write zero under the apparent width interpretation.

The store groups nevertheless retain distinct addresses and order:

- The first base receives stores at 2H, an adjusted destination H + ((H masked to 24 bits) logically shifted right by 14), 2H again, and H.
- The second base has the corresponding four-store pattern.
- Four subsequent bases have stores at 2H and the adjusted destination, followed by stores at 256H plus a dependency-produced displacement and at 256H itself. Calls occur before the displacement-dependent stores.

Most narrowed values in these groups are zero. One displacement-dependent store instead narrows the quantity obtained by masking a base to 30 bits, shifting right by 20, and then left by 15. Its 16-bit result can be zero or 0x8000; it is not necessarily zero.

After the final group, a further address is formed by masking the last base to 24 bits and shifting right by eight. A captured dependency result’s low 16 bits are written at twice that address. Zero is written at the address itself.

The same captured low halfword is then written twice at twice the last base, each followed by a zero store at that base. Four further zero stores alternate between 8,388,608 and 4,194,304 times the base’s unsigned upper 16 bits. The phase ends with another shared clear.

### Zero-derived and returned-address clearing

A following call sequence uses intermediates explicitly set to zero. The next direct block contains twelve 16-bit zero stores whose represented numeric destinations all reduce to zero.

There is no null guard. These accesses remain part of the static contract even if numeric address zero would fault in a particular environment.

Further calls produce pointer-like values. One ordinary result supplies a pair of zero stores at twice its numeric address and at the address itself. Four secondary outputs then supply additional clearing groups: three groups contain two such pairs, and the last contains one pair.

Validity, provenance, and ownership of these returned addresses are unknown.

A different shared location is next assigned an expression that evaluates to zero. Its later three explicit reads are described separately below.

### Byte-selected publication and word layouts

A long later phase alternates call groups with byte writes and 32-bit publications.

For explicitly unsigned-byte-selected writes, a byte is read from a computed source address, zero-extended, and used as a numeric destination selector. The destination is selector + 17, hence lies from 17 through 272 inclusive.

Published bytes include zero, low eight bits of shifted results, low eight bits of captured word contents, and extracted upper bits of captured words. Selector sources include scaled values plus one, sometimes based on an earlier selector rather than a fresh dependency result.

Many selectors are reread after calls. The new read must remain distinct even when its address matches an earlier read. Conversely, a captured word supplying byte data remains that captured word across intervening calls unless an explicit reload is represented.

Visible layouts include:

- 32-bit stores at scaled numeric values plus 20.
- Byte stores at a full-width derived base plus 17 and plus one.
- A byte store at a derived base plus 28.
- Word reads at offsets zero and four from a derived base.
- Passing an address 12 bytes beyond such a base to a dependency.

The scaling factors and address origins differ. These offsets do not establish one common structure or allocation.

### Three reads of the shared selector

A shared selector appears in three explicit reads. Its declaration width is unavailable; denote the observations **R₁**, **R₂**, and **R₃**. These are not necessarily byte-sized selectors.

**First observation.** R₁ is converted to a represented unsigned 32-bit value and supplies a zero-valued byte store at R₁ + 17. After intervening calls and another publication, the captured value supplies call arguments, including a left shift by two. A later unsigned byte read uses source address 2R₁ + 1. That byte is a new memory observation, not another read of the shared selector.

**Second observation.** Much later, after a separate shared value has been captured and a call group has completed, R₂ supplies the destination R₂ + 17 for a byte store of that captured shared value’s low eight bits. No eight-bit destination-selector bound is established for this expression.

**Third observation.** Following further calls, R₃ is captured and converted to a represented unsigned 32-bit value. It supplies the destination R₃ + 17 for a byte store of the captured shared value logically shifted right by 22 and narrowed to eight bits.

After another five-call group, the function reads a 32-bit word at 64R₃. If that word is **W**, it writes W as a 32-bit value at 4W + 20. This uses the captured third selector observation, not a new shared-selector read.

Calls and writes separate these observations. Equality of R₁, R₂, and R₃ is not guaranteed. Extension and signedness details dependent on the missing declaration remain **documented_only**.

### Three reads of another shared location

The shared location initially assigned zero is later cleared again. Its three explicit observations have different roles; denote them **N₁**, **N₂**, and **N₃**.

**First observation.** N₁ is captured after a derived word publication and before subsequent calls. After two calls followed by a five-call group, N₁ shifted left by five is written as a 32-bit value at a dependency-derived destination of the form four times a result plus 20. Later shared changes do not replace this captured value.

**Second observation.** Much later, the shared location is explicitly cleared. Five calls follow, then a direct 32-bit zero store at a derived destination. Only then is N₂ read.

After further calls, N₂ supplies:

- The low byte written using R₂.
- Call arguments derived from N₂ shifted left by two and logically right by six.
- The byte obtained from N₂ logically shifted right by 22, written using R₃.

The preceding clear does not establish that N₂ is zero: calls or aliased writes may have changed storage before the read.

**Third observation.** After the 32-bit read at 64R₃ and the store of W at 4W + 20, the shared location is read again. N₃ is multiplied by 33,554,432, and that destination component is captured before another five-call group. The function then writes the previously captured W at 33,554,432N₃ + 20.

Neither N₁ nor N₂ may substitute for N₃, and the destination is not recomputed from a later shared value after the calls.

### Reads involving numeric address 0x44

The shared storage represented at numeric address 0x44 participates in three separated observations, followed by a distinct computed-address read.

First, a derived word is read and shifted left by ten. A byte constant 8 is written at a full-width derived base plus 17. A read of the shared storage at 0x44 supplies the second explicit argument of the next indirect call.

Four more calls follow that call. The same base-plus-17 destination then receives byte constant 5. A **second read** of the shared storage at 0x44 supplies an argument of the next call. The first observation must not be reused across these calls.

Much later, after another dependency result **T** is obtained, a **third read** supplies the value for a direct 32-bit store at 8T + 20.

The function then extracts **E** by masking T to 30 bits and shifting logically right by 20. E ranges from zero through 1023. After five calls, it reads a 32-bit value at **E + 0x44**, and writes that value at four times the latest dependency result plus 20.

This last access is a computed-address read. It coincides numerically with 0x44 only when E is zero, and remains a separate observation even then. No stability or alignment guarantee is established.

### Final shared publication and terminal loop

A dependency-produced unsigned 32-bit value is shifted logically right by 18 and stored in another shared location. The published result is between zero and 0x3fff. A later similarly shifted result is passed to dependencies without a corresponding visible write to that shared location.

Additional word stores and calls precede the loop. Before entry, an index is zero, so the selector source reduces to numeric address one. The function reads that unsigned byte and writes the low byte of a dependency result shifted left by two at selector + 17.

Each loop iteration contains:

- Five indirect calls, the first receiving the current shifted value and the captured selector shifted left by 18.
- A fresh unsigned byte read at numeric address one.
- A byte store at the newly read selector + 17.
- Five further indirect calls, the first receiving the preceding group’s final result shifted left by two.

The first in-loop store uses the low byte of the initially captured shifted value logically shifted right by 22. After the second call group, that byte-data source is set to zero. Corresponding stores in subsequent iterations therefore write zero.

Separately, the final result of the second call group, shifted left by two, supplies the next iteration’s current call value. The loop has no visible exit condition.

## Side effects

Established direct effects are ordered memory reads and writes, shared-state updates, indirect calls, and terminal repetition.

Repeated equal-value stores and repeated reads remain distinct. Captured values remain distinct from later reloads. Calls may change shared storage, selector storage, pointed-to memory, or address-related state.

No explicit allocation, release, file operation, or logging operation is visible. This absence does not constrain dependencies or establish resource neutrality.

There is no rollback, transaction boundary, explicit error result, or recovery branch. A fault, trap, or nonreturning dependency may leave earlier effects intact. Concurrency safety, barriers, interrupt behavior, and atomicity are unknown.

## Dependencies

Only F-ce5cd2e8de12 has a supplied resolved opaque function ID. IDs for indirect dependencies are unavailable: **documented_only**.

The first target depends on entry link-register state. Later targets are constructed from numeric target expressions. Similar expressions do not establish identical callees or equivalent behavior.

Calls have zero through four explicit arguments. Results are consumed through ordinary 32-bit values, paired 32-bit components, and secondary register channels. Many calls have no explicit result check.

No dependency contract establishes normal return, global preservation, pointer validity, allocation behavior, or ownership and release responsibilities.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Repeated initial writes.** If the opening calls return and destinations are writable, 128P receives V four times and then zero four times. A final zero alone does not satisfy the trace.

2. **Distinct clearing observations.** If the three early shared reads produce A = 1, B = 2, and C = 3, the first two zero-store destinations are 192 and 64. The remaining four alternate between 1,048,576 and 524,288.

3. **Byte versus shared selector.** An explicitly unsigned byte selector of 0xff selects destination 0x110. If the shared selector supports an observation of 0x1000, its corresponding destination can instead be 0x1011; no byte-range bound applies.

4. **Captured shared data.** If N₁ is one and a dependency subsequently changes its shared source, the later N₁-based word publication still contains 32 under target-width arithmetic.

5. **Second and third observations.** If N₂ is 0x00c000ab, its two byte publications contain 0xab and 3. If the later N₃ is one, the W-publication destination is 0x02000014, independently of N₂.

6. **Separate 0x44 observations.** Different values observed at 0x44 across intervening calls must reach their respective call arguments or direct word publication. If E is one, the later computed word source is 0x45, not 0x44.

7. **Narrowing exception.** A shifted base has a zero low halfword, but the extraction-and-left-shift expression used for one displaced halfword store can produce 0x8000.

8. **Loop transition.** If the loop is reached and calls return, its first in-loop byte may reflect the initial captured value. Later corresponding stores are zero, with destinations determined by fresh reads at address one.

9. **Invalid low memory.** If numeric address zero is inaccessible, the zero-derived halfword stores may prevent later execution. No error code or successful return is established.

## Uncertainties

The following remain **documented_only**:

- Application purpose and validity of the represented function boundary.
- Exact calling convention, hidden inputs, and secondary output channels.
- Indirect dependency identities and effects.
- Memory map, byte order, permissions, alignment, and low-address semantics.
- Shared-symbol declarations, widths, signedness, and overlapping storage.
- Exact instruction semantics behind signed shifts and overflowing arithmetic.
- Reachability of later phases and behavior outside the supplied visible representation.
- Ownership effects, termination, synchronization, and fault handling within dependencies.

No stability assumption is implicit for repeated shared reads.

## Evidence

The evidence is exclusively the supplied static representation: explicit argument forms, access widths, separate shared observations, ordered stores, dependency-result data flow, arithmetic destination construction, and unconditional terminal repetition.

Accompanying warnings report removed unreachable material and overlapping shared symbols. They limit completeness and storage-layout confidence; they do not establish semantics for omitted regions.

Application-level intent is inference only. No implementation access, runtime execution, or runtime tests have been performed.
