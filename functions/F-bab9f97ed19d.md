<!-- Trusted provenance: F-bab9f97ed19d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-bab9f97ed19d

## Purpose

F-bab9f97ed19d specifies an interaction whose externally relevant behavior consists of calculated memory accesses, opaque dependency invocations, retained dependency outputs, and a final indirect control transfer.

No application-level purpose is established. In particular, the presence of a global assignment does not establish initialization, reset, recovery, or successful completion.

The supplied static representation supports a direct-access inventory of **42 eight-bit writes, two 16-bit reads, one 32-bit write through a retained pointer, and one separate global assignment of unknown storage width**. This inventory describes the displayed path, not an unconditional promise that every access occurs. Execution may stop at an earlier dependency invocation, arithmetic operation, or memory access.

This contract describes observable relationships rather than an implementation recipe. Access positions identify ordering boundaries; they do not describe a loop, an array, or a contiguous output object.

**Evidence status:** established statements below concern the supplied static representation. Environmental interpretations are identified as **[INFERENCE]**. Unresolved behavior is **documented_only**. No runtime tests have been performed.

## Interface

### Inputs

No explicit parameters are exposed. Nevertheless, the represented behavior consumes incoming machine state:

| Input | Represented width and interpretation | Observable use |
|---|---|---|
| Entry byte | Eight bits | Payload of the first six byte writes |
| Entry word | Signed 32-bit quantity | Calculated addresses, dependency arguments, and a retained scaled value |
| Return-link quantity | Signed 32-bit, address-like | Selection of the first indirect dependency target |

The actual entry convention, register obligations, and admissible entry states are **documented_only**. An empty explicit parameter list is not evidence that these inputs are absent.

Dependencies supply additional inputs during execution: primary 32-bit results, secondary machine outputs, a pointer, and a 64-bit result. A secondary output is not established as an ordinary language-level return value.

### Outputs

No meaningful returned value, status code, returned allocation, or ownership-bearing result is established.

Observable outputs are:

- Dependency invocations and their exposed argument positions.
- Direct reads and writes, including their relative order.
- Changes to the distinguished global.
- The final control-transfer attempt.

An invocation with no explicit arguments may still consume implicit machine state.

### Widths, layout, and arithmetic

A byte access covers eight bits; each direct read covers 16 bits; the retained-pointer write covers 32 bits. These widths establish neither atomicity nor alignment requirements. Byte order and device-memory behavior are unknown.

The global receives a quantity derived as eight bits, but its declaration is unavailable. Its storage width and assignment conversion are **documented_only**. It is therefore excluded from the count of established byte writes.

Most calculation words are represented as 32 bits. Scaling of the retained unsigned result uses unsigned 32-bit arithmetic, retaining the low 32 bits. Eight-bit payload selection retains the low eight bits.

Other scale factors describe value dependencies subject to environmental arithmetic semantics. They are not unconditional promises of unlimited-precision multiplication or wrapping arithmetic. Signed overflow, signed left shifts, address overflow, and pointer/integer conversions remain unresolved.

One address calculation includes a right shift of 32 positions applied to a represented 32-bit signed quantity after a two-position left shift. Its result cannot be established from ordinary in-range shift rules. Neither zero, a widened intermediate, nor a masked shift count may be assumed.

### Conditions for a completed observation

Each reached invocation requires an executable target. Each reached memory access requires usable storage and permission for its full width. Retained-pointer storage must remain usable until the later word write.

These are environmental conditions, not validations performed by F-bab9f97ed19d. No direct null, bounds, permission, alignment, or lifetime check is visible.

## Behavior

### Ordering and observation boundaries

The displayed path contains no visible data-dependent recovery branch. Opaque dependencies can nevertheless prevent progress or change the state on which later behavior depends.

For reference, **byte positions 1–42** number only the direct eight-bit writes in their displayed order. The global assignment and retained-pointer word write are separate events.

The first ordinary indirect target depends on the entry return-link quantity displaced by 4094. Subsequent ordinary targets depend on embedded code-location quantities with the same displacement. This relationship does not resolve dependency identities or establish recursion.

Dependency invocations remain observable even when their results are discarded or their arguments happen to be zero. Repeated argument patterns do not permit calls to be merged or omitted. Likewise, a dependency-produced result forwarded unchanged must not be replaced with the input supplied to its producer.

A completed direct write establishes an effect at that observation boundary. It does not establish persistence across later dependency invocations.

### Payload continuity

The byte stream has five payload classes:

| Byte positions | Payload requirement |
|---|---|
| 1–6 | Entry byte |
| 7 | Low eight bits of that write’s calculated destination quantity |
| 8–20 | Retained middle byte |
| 21 | Bits 19–26 of the retained unsigned result |
| 22–42 | Retained three-bit quantity, numerically 0–7 |

Bit numbering starts at zero for the least significant bit.

The **retained unsigned result** is the unsigned 32-bit dependency result associated with position 8. The **middle byte** is its low byte after eightfold unsigned scaling. Later primary results do not redefine either retained quantity.

The **retained product** is the entry word scaled by 32768 and represented as a signed 32-bit quantity. Its unsigned bit interpretation supplies a high byte from bits 24–31. The **three-bit quantity** is that high byte divided by 32 with the fractional part discarded: it selects the retained product’s upper three bits.

Before position 36, selection of the three-bit payload does not cumulatively modify the retained high byte. At position 36, the represented high-byte state itself becomes the three-bit quantity. Positions 37–42 use that reduced value directly, without reducing it again.

These are retained-value relationships exposed by the representation. They do not establish a general calling-convention guarantee that dependencies preserve arbitrary machine state.

### Address and argument profiles

A **fresh result** means the primary result from the producing dependency occurrence for a particular observation. Different occurrences may produce equal values and therefore equal destinations.

The ordinary address profile is a byte destination equal to eight times the fresh result, followed by an invocation with two equal explicit arguments, each equal to 16384 times that result. This profile applies at positions 1–6, 15–19, and the ordinary positions within 22–42.

The remaining profiles are:

- **Destination-derived payload, position 7.** The destination remains eight times the fresh result. The following invocation has three explicit arguments: two copies of 16384 times that result, followed by the destination quantity.
- **Retained unsigned addressing, position 8.** The destination is sixteen times the retained unsigned result. The following invocation receives two copies of that result scaled by 32768. These calculations use the unsigned 32-bit interpretation.
- **Entry-derived addressing, position 9.** The destination is 65536 times the entry word. The following invocation receives two copies of the entry word scaled by 134217728.
- **Large-scale fresh addressing, positions 10–12.** Each destination is 8192 times its fresh result. The following invocation receives two copies of that result scaled by 16777216.
- **Retained-product addressing, position 13.** The destination is 4096 times the retained product. The following invocation receives two copies of the retained product scaled by 8388608.
- **First-read profile, position 14.** The destination is 8192 times the fresh result. The following invocation receives that result scaled by 4096 first and the first read quantity second.
- **Fourfold argument profile, positions 20–21.** Destinations remain eight times the fresh result, but the following invocation receives two copies of four times that result.

The ordinary late profile has several exceptions:

| Position | Address or invocation exception |
|---|---|
| 23 | Destination is twice the unresolved width-boundary-shift result; following arguments are two copies of that result scaled by 4096 |
| 25 | Destination is 256 times the retained pointer’s integer address value; following arguments are two copies of that address value scaled by 524288 |
| 30, 37, 41 | Ordinary destination, but the following invocation has no explicit arguments |
| 32 | Destination is 2048 times the auxiliary word; following arguments are two copies of that word scaled by 4194304 |
| 36 | Ordinary destination; the following invocation receives only the second read quantity |
| 38 | Ordinary destination; an additional word write precedes a three-argument invocation |

Every listed following invocation is subject to execution reaching it. At the read and combined-write boundaries, the intervening direct accesses are mandatory ordering constraints, not optional dependency activity.

**[INFERENCE]** If all relevant signed calculations are interpreted as wrapping 32-bit operations, the position-13 destination depends only on the entry word’s lowest five bits, and both following arguments are zero. That conditional simplification does not remove the invocation.

### Read and global-visibility requirements

**First read.** At position 14, the byte write precedes a 16-bit read beginning 56 bytes beyond the fresh result scaled by 4096. The invocation consuming the scaled base and read quantity follows the read. No dependency invocation separates that byte write and read.

The offset is measured in bytes. It does not establish a structure field, allocation extent, or buffer-capacity guarantee. The read quantity’s signed interpretation and extension into a wider argument are **documented_only**.

**Global assignment.** After the first-read boundary and further dependency activity, but before position 15, the distinguished global receives the middle byte. The immediately following invocation receives two explicit zeros.

The assignment must be observable before that invocation begins. Persistence after the invocation is not required: the dependency may modify the global. Its name supplies no evidence of application meaning.

**Second read.** At position 36, the byte store precedes a 16-bit read beginning 32 bytes beyond the retained pointer’s integer address value scaled by 128. The next invocation consumes that read quantity as its sole explicit argument. No dependency invocation separates the store and read.

This is a calculated address based on the pointer’s integer value, not a read directly through the retained pointer.

### Retained dependency information

The **retained pointer** comes from a secondary output between positions 24 and 25. Its integer address value determines the position-25 destination and the second-read address. The pointer itself is later used for the direct 32-bit write.

A separate **auxiliary word** is captured from another secondary output between positions 25 and 26. It determines the position-32 destination and appears unchanged as the second explicit argument at four later boundaries: between positions 32–33, 33–34, 34–35, and 35–36. At each boundary, the first argument is four times a fresh primary result.

The **combined word** is four times the fresh primary result associated with position 38. It is distinct from the auxiliary word.

Other retained-output obligations include:

- Between positions 20 and 21, one single-argument invocation uses twofold, rather than fourfold, scaling of a primary result.
- Between positions 22 and 23, three dependency-produced primary words are each forwarded unchanged after their respective producers have been invoked with fourfold-scaled inputs. The forwarded words are the outputs, not those scaled inputs.
- Between positions 23 and 24, a dependency produces 64 bits. A later invocation receives its low 32-bit portion first and high 32-bit portion second. This argument order is independent of memory byte order.
- Seven distinct secondary-output occurrences are forwarded unchanged at single-argument boundaries between positions 25–26, 26–27, 27–28, 28–29, 31–32, 39–40, and 40–41.
- Between positions 38 and 39, another dependency-produced primary word is supplied twice unchanged.
- Between positions 39 and 40, a separate invocation receives four times a fresh primary result first and the combined word second. Its second argument is not the auxiliary word.

These relationships do not collapse the intervening invocations into aggregate operations. Additional dependency activity occurs before position 1, between direct accesses, and after position 42.

### Combined memory effect

At position 38, the required direct-access order is the byte write followed by the 32-bit write through the retained pointer. The word payload is the combined word, derived from the same primary result that selects the byte destination.

Only after both writes does the following dependency receive three copies of the combined word. No dependency invocation separates the two stores.

If the byte destination overlaps the retained-pointer storage, the word write is later. The resulting byte pattern depends on byte order and access semantics. The contract does not impose non-overlap.

### Completion and interruption

After the remaining dependency activity, F-unknown-0002 is associated with immediate zero and a location operand. Its result is used as an indirect invocation target.

The supplied terminal representation is classified as nonreturning, but that classification does not establish a concrete runtime outcome. No particular exception, signal, handler, crash report, or destination is known. No meaningful normal-return result is established.

If an earlier dependency does not return, later accesses and the terminal transfer are not required.

## Side effects

The direct-access inventory is limited to the widths stated in Purpose. Dependencies may add memory accesses, global changes, resource effects, or control transfers at any invocation boundary.

Calculated destinations may repeat or overlap one another, the global, retained-pointer storage, or other environmental state. The byte writes are not established as members of one allocation or a shared layout.

No direct allocation or deallocation is visible. Receiving the retained pointer establishes none of the following:

- Allocation provenance or ownership transfer.
- Exclusive access or permission to retain the pointer.
- A release obligation.
- Lifetime extension across intervening calls.

Unknown dependencies are not assumed to preserve globals, keep storage alive, or refrain from releasing memory.

No explicit error result, retry, rollback, or recovery path is visible. Interrupted execution can expose a completed prefix of effects. There is no direct undo of earlier effects. Atomicity and partial completion of a faulting multi-byte access remain **documented_only**.

## Dependencies

### F-unknown-0001

Documentation-local opaque identity for the unresolved ordinary indirect-dependency population. It does not imply that every occurrence reaches the same implementation, or that different occurrences necessarily reach different implementations.

The population consumes exposed arguments and produces primary words, secondary outputs, the retained pointer, and the wide result. Complete calling conventions, implicit inputs, memory effects, argument retention, ownership rules, and return guarantees are **documented_only**.

### F-unknown-0002

Documentation-local opaque identity for the terminal instruction-related mechanism. Its execution semantics, interpretation of the location operand, and resulting indirect target are **documented_only**.

Neither dependency identity is a resolved implementation identity supplied for an inspected callee.

## Acceptance examples

These are conditional static examples, not executed tests. Each assumes execution reaches the observation, preceding dependencies return, accesses are permitted, and the environmental arithmetic interpretation supports the stated quantities.

1. **Entry-byte continuity.** Entry byte 165 and fresh result 3 at any of positions 1–6 require payload 165 at destination 24. The following two explicit arguments are both 49152.

2. **Destination-derived byte.** Fresh result 33 at position 7 gives destination 264 and payload 8. The following arguments are 540672, 540672, and 264, in that order.

3. **Retained unsigned value.** Retained unsigned result 33 gives middle byte 8, position-8 destination 528, and duplicate arguments 1081344. Unrelated later primary results do not change the middle byte.

4. **Field limits.** Retained unsigned result 524288 gives position-21 payload 1. A value of 134217728 gives payload zero because its set bit lies above the retained eight-bit field.

5. **First-read visibility.** Fresh result 1 at position 14 requires the byte write at 8192 before the two-byte read starting at 4152. The consuming invocation follows with first argument 4096 and second argument derived from that read.

6. **Global visibility without preservation.** At entry to the invocation receiving two zeros, the global assignment has already occurred. That invocation subsequently overwriting the global is compatible with this contract.

7. **Wide-result partition.** A wide result with low word 2 and high word 1 is forwarded as first argument 2 and second argument 1, regardless of memory byte order.

8. **Pointer-derived addresses.** Retained pointer address value 64 gives position-25 destination 16384, duplicate arguments 33554432, and second-read start 8224. The second read is not at address 64.

9. **Combined-write order.** Fresh result 3 at position 38 requires the byte write at 24, then a 32-bit write of 12 through the retained pointer, then an invocation receiving 12 three times.

10. **Distinct retained arguments.** Auxiliary word 77 and combined word 12 require second argument 77 at the four auxiliary boundaries, but second argument 12 at the later combined-word boundary.

11. **No repeated reduction.** Product high byte 224 gives three-bit payload 7. Writes after the second-read boundary continue using 7, not zero from reducing 7 again.

12. **Unresolved shift and interrupted execution.** Position 23 has no unconditional numerical destination. A preceding nonreturning dependency permits the observed execution to end without that write or any later event.

## Uncertainties

The following remain **documented_only**:

- Application intent, entry convention, and real-environment reachability.
- Resolved dependency identities and complete machine contracts.
- Signed overflow, signed shifts, address wrapping, and pointer conversions.
- The width-boundary right shift used for position 23.
- Signed interpretation and wider extension of the 16-bit read quantities.
- Global storage width, conversion, meaning, and preservation.
- Byte order, alignment, address mapping, permissions, and device-memory semantics.
- Pointer validity across intervening dependency invocations.
- Allocation provenance, ownership, retention, and release obligations.
- Atomicity, partial faults, exception handling, and terminal-transfer behavior.

No application intent is inferred from symbol names, repetition, or the terminal classification. These unknowns prevent an unconditional executable interpretation; they do not erase the established access ordering and retained-value distinctions.

## Evidence

This contract is based on static inspection of the supplied representation. Prior prose, reviewer labels, comments, and symbol names are not independent behavioral authority.

The represented direct accesses support the width inventory and ordering constraints. Their value dependencies support payload continuity, calculated-address profiles, retained consumers, wide-result partition, and explicit argument distinctions. The wrapping-arithmetic conclusion is marked as an inference rather than an established runtime rule.

A notice concerning omitted unreachable material establishes neither that material’s behavior nor actual runtime reachability.

No runtime execution, dependency-implementation inspection, architecture-level validation, or independent instruction verification has been performed.
