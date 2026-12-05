<!-- Trusted provenance: F-f5bb8ba5af9c; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-f5bb8ba5af9c

## Purpose

F-f5bb8ba5af9c performs an ordered sequence of indirect calls, shared-state accesses, and computed-address memory operations, followed by an unconditional repeating call-and-write sequence. No normal return path is represented.

Its observable result is an execution trace, not a bounded transformation of the explicit input storage. Destinations depend on numeric addresses, incoming machine state, shared values, dependency results, and selector bytes. Some represented accesses target address zero or other low addresses.

Repeated clearing suggests initialization as a possible intent. Device, reset, configuration, and protocol semantics are not established.

All later behavior is conditional on reaching it. An invalid access, nonreturning dependency, or external interruption can prevent subsequent effects.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit consumption in the supplied body. |
| Second argument | 32 bits | No explicit consumption in the supplied body. |
| Address argument | 32-bit address | Halfword destination and numeric seed for scaled destinations and call arguments. |
| Payload argument | 16 bits | Halfword-store value in the opening sequence. |

The address argument’s signed-halfword pointee annotation does not establish storage length, ownership, or validity of scaled numeric addresses. The first two arguments’ lack of explicit consumption does not establish their irrelevance to the complete machine-level interface.

Contract notation:

- **P**: numeric value of the address argument.
- **D**: payload’s 16-bit pattern.
- **H**: low sixteen bits of the incoming signed-halfword machine-state value shifted left by five.
- **J**: low sixteen bits of P shifted left by seven.

Shift expressions involving signed values remain subject to the arithmetic limitations below.

### Implicit inputs and shared storage

Implicit inputs include incoming machine-state values, an incoming control-flow address, dependency results, paired-word results, secondary result-channel values, selector bytes, and words read from computed or fixed addresses.

Shared locations receive independent contract designations:

| Designation | Established role |
|---|---|
| **G-seed** | Address seed evaluated three times immediately after the initial eighteen halfword stores. |
| **G-A** | Shared location cleared repeatedly at separated positions. |
| **G-B** | Shared location cleared twice and read at three distinct positions. |
| **G-C** | Shared value consulted repeatedly for numeric destination construction. |
| **G-D** | Shared destination assigned an unsigned dependency result shifted logically right by eighteen. |

These designations do not imply disjoint storage. Exact shared-access widths and overlap relationships are not fully established. G-seed and the three G-B captures are consumed as 32-bit quantities.

A shared location’s current contents and an earlier retained capture are distinct inputs. Later writes or dependency mutations may change the former without changing the latter.

### Outputs and execution preconditions

There is no represented return value or normal completion. Observable outputs comprise calls, memory writes, shared-state changes, and continued execution or environmental failure.

Progress requires reached call targets to be executable and reached memory accesses to be valid for their widths and applicable alignment rules. No visible validation establishes these conditions.

Valid storage at P alone is insufficient. Execution also uses scaled numeric addresses, dependency-derived destinations, shared storage, address zero, address one, and other low addresses.

## Behavior

### Widths and arithmetic

Explicit memory operations distinguish unsigned byte reads, byte writes, 16-bit halfword writes, and 32-bit word reads and writes. Some dependency results occupy 64-bit containers, with their low and high 32-bit portions consumed separately.

Byte and halfword writes retain the low eight and sixteen bits respectively. Selector reads obtain unsigned eight-bit values, not pointer-width addresses.

Unsigned masks and logical right shifts support definite range conclusions. Signed left shifts, potentially overflowing signed multiplication, and numeric-address conversions do not establish portable arithmetic semantics. Address formulas describe represented calculations; they do not impose universal mathematical-integer or wraparound behavior where that behavior is unresolved.

Multiplication of P is numeric address construction, not ordinary array indexing within an object based at P.

### Opening calls and eighteen halfword writes

Four indirect calls precede the first direct halfword write:

1. A call receives twice P and an incoming machine-state word shifted left by four.
2. A call has no explicit arguments.
3. A call receives twice P in both explicit argument positions.
4. A call has no explicit arguments.

The first target depends on the incoming control-flow address. Other opening targets use embedded executable-address quantities and offsets. A call without explicit arguments may still consume machine-level state.

The next eighteen operations are halfword writes without an intervening call:

| Positions | Ordered destinations | Stored patterns |
|---|---|---|
| 1 | 2P | D |
| 2 | P | H |
| 3–4 | 128P, 64P | D, H |
| 5–10 | Three repetitions of 128P, 64P | D, J |
| 11–18 | Four repetitions of 128P, 64P | Zero, J |

Each repetition is a separate write. Final memory contents alone do not capture this behavior.

No null or alias check appears. If P is zero and the accesses are supported, all eighteen destinations are zero.

### Three G-seed evaluations

Immediately after those writes, G-seed is evaluated three times before the next write:

| Evaluation | Retained role |
|---:|---|
| First | Seed supplying the final four destinations below. |
| Second | Seed supplying a destination scaled by 32. |
| Third | Seed supplying the first destination, scaled by 64. |

For captured values **S-first**, **S-second**, and **S-third**, six halfword zero writes follow:

| Write | Destination |
|---:|---|
| 1 | 64 × S-third |
| 2 | 32 × S-second |
| 3 | 1,048,576 × S-first |
| 4 | 524,288 × S-first |
| 5 | 1,048,576 × S-first |
| 6 | 524,288 × S-first |

The second destination is computed before the first write. No dependency call intervenes in this region.

The three evaluations need not return equal values: concurrent mutation or read-sensitive storage could distinguish them. A write aliasing G-seed does not introduce a new evaluation or change these retained destinations.

### Shared clears and dependency-result propagation

G-A is cleared repeatedly, with calls and memory effects between clears. Clearing does not establish reset semantics, and its exact shared-store width remains unresolved.

Indirect calls propagate zeros, retained words, duplicated words, shifted quantities, paired-word results, and secondary result-channel values. Results become later call arguments, destination seeds, offsets, or stored data.

No visible success check precedes these uses. Zero is not established as either a success or failure indicator.

### Derived-address halfword operations

A middle region interleaves calls and halfword-write groups. For an explanatory numeric seed **B**, destination families include:

- 2B and B.
- B plus the logical right shift by fourteen of B’s low twenty-four bits.
- 256B.
- 256B plus a dependency-produced offset.

When B is formed from a 32-bit quantity shifted left by sixteen, the masked offset is a multiple of four from zero through 1020 inclusive.

Groups distinguish doubled-seed writes, masked-offset writes of retained halfwords, direct seed writes, and dependency-offset writes followed by separate writes at 256B. Some destinations are written repeatedly within one group.

One halfword extraction masks a word to thirty bits, shifts logically right by twenty, shifts left by fifteen, and narrows to sixteen bits. Only original bit twenty survives: the resulting halfword is zero or 0x8000.

Further groups consume secondary result-channel addresses, writing zeros or retained halfwords at those numeric addresses and their doubled forms. No bounds, ownership, or preservation guarantees follow from those channels.

### Explicit address-zero writes

A later region establishes zero-valued address seeds. Four consecutive halfword zero writes target represented address zero. Eight more halfword zero writes follow at scaled destinations that also resolve to zero.

These twelve writes are neither guarded nor redirected. Writable low memory could permit progress; invalid low memory could stop execution. No recovery branch or structured error result is represented.

### Selector-directed bytes and word layouts

A recurring byte-write form reads an unsigned selector byte, adds seventeen, and writes one byte at that numeric destination. Such destinations range from 17 through 272 inclusive.

Selector-source calculations include scaled quantities plus one, using factors such as two, four, 32, 64, 128, 1024, 2048, and larger powers of two. Seeds include previous selectors, dependency results, and retained captures.

Stored bytes include zero, low bytes of retained words, shifted fragments, and literals. Calls often intervene before a selector source is reread. An unchanged source address does not guarantee an unchanged selector or destination.

Some expressions require both a word read and a selector read before a byte write. Their relative read order remains unresolved where the representation does not establish separate sequencing.

Direct byte destinations also occur:

- A retained base plus seventeen, followed by that base plus one.
- A computed base plus twenty-eight.
- A retained base plus seventeen receiving literal eight, then literal five after intervening calls.

The eight-to-five transition is observable independently of the final value.

Word operations frequently use displacement twenty from scaled bases. Other groups read adjacent words at offsets zero and four and pass the address at offset twelve to a dependency. These displacements establish access layout, not a record type.

The fixed address 68 supplies word reads at multiple positions. Separate accesses are not a guaranteed stable snapshot.

### G-B: three captures with distinct consumers

G-B has three represented reads. Its clears do not justify replacing any capture with zero.

#### First capture: retained word-store value

The first read occurs after a computed word write in the word-storage region. Its captured 32-bit value survives intervening calls, is shifted left by five, and is stored as a word at four times a later dependency result plus twenty.

The stored value comes from this first capture, not a fresh G-B read at the destination write.

#### Second capture: bytes and call arguments

Much later, G-B is cleared again. Five indirect calls precede a computed word zero write. Only after that write is G-B read a second time.

This capture supplies:

- Its low byte for a direct byte write at a G-C-derived base plus seventeen.
- A left shift by two and a logical right shift by six for dependency arguments.
- Its logical right shift by twenty-two, narrowed to a byte, for a later direct byte write.

The two byte destinations consult G-C at different positions. The second G-B capture remains their value source despite intervening calls.

The G-C value used for the later byte destination is captured **before that byte write**. Designate this retained value **C-retained**. That write therefore targets C-retained + 17.

#### Retained G-C base, then third G-B capture

After the byte write at C-retained + 17, five indirect calls occur. A subsequent 32-bit word read uses address **64 × C-retained**.

There is no fresh G-C read between those five calls and this scaled word read. The preceding byte destination and the subsequent word-read address use the same retained capture.

Consequently:

- If the byte write aliases G-C, changing G-C does not change C-retained.
- Dependency mutation of G-C during the five calls does not change the scaled read address.
- Mutation of memory at 64 × C-retained may change the word eventually read there. A retained address is not a retained memory value.

Designate that word **W**. The next computed word write stores W at **4W + 20**.

Only after this word read and word write does the third G-B read occur. For its captured value **T**, a base of **33,554,432 × T** is computed and retained. Five further indirect calls precede a word write of retained W at:

**33,554,432 × T + 20**.

T must not be replaced by the second G-B capture. Intervening calls and memory effects, including the write at 4W + 20, may change G-B. Conversely, mutation after the third capture does not cause its destination base to be recomputed.

### Bounded results and shared-state independence

An unsigned 32-bit dependency result is shifted logically right by eighteen and assigned to G-D. The assigned numeric value is between zero and 16,383 inclusive.

A captured value reduced in this way, then shifted logically right by nineteen, necessarily produces zero. This conclusion concerns the retained quantity, not G-D’s contents after intervening calls.

Repeated G-C consultations elsewhere remain distinct. The established reuse of C-retained in the preceding region does not imply that all G-C accesses share one capture.

### Terminal repeating sequence

Before the loop, a dependency result shifted left by two is retained as a 32-bit quantity. A retained zero seed makes the selector source address one. The function reads that selector and stores the shifted result’s low byte at selector plus seventeen.

Each loop iteration contains, in order:

- Five indirect calls.
- A fresh unsigned selector read from address one and a selector-directed byte write.
- Five more indirect calls, producing the result shifted left by two for the next iteration.

The first call receives the current shifted result and the most recently retained selector shifted left by eighteen.

The first iteration’s internal byte write uses the pre-loop retained shifted word logically shifted right by twenty-two, narrowed to eight bits. At that iteration’s end, the retained value supplying this particular byte write becomes zero. Subsequent corresponding writes therefore store zero.

The separately updated shifted result continues to affect calls. Those calls are not redundant merely because the byte value becomes zero.

No loop exit, timeout, normal return, or loop error branch is represented.

## Side effects

Established effects include:

- Ordered byte, halfword, and word writes, including repeated writes to identical destinations.
- Selector, computed-word, fixed-address, and shared-state reads.
- Shared clears and result assignments.
- Indirect calls with unresolved effects.
- Unbounded repetition if execution continues.

Read multiplicity and capture lifetimes matter. G-seed has three closely grouped evaluations. G-B has three separated captures. C-retained supplies both a byte destination and a later scaled word-read address across five calls, without a new G-C read.

No explicit allocation, release, reference counting, or ownership transfer is established. Passing an address does not establish dependency retention, ownership, or release.

No synchronization, atomicity, barrier, rollback, or transaction boundary is established. Earlier effects are not visibly undone after a later failure.

## Dependencies

F-f5bb8ba5af9c is the only supplied opaque function identity. No opaque IDs are supplied for the indirect dependencies; their identities remain **documented_only**. No identities are invented or inferred from similar target constructions.

Call-site evidence establishes varying explicit argument counts and consumption of word, paired-word, and secondary-channel results.

Dependency signatures, global-state effects, memory effects, ownership rules, preservation guarantees, failure behavior, and nonlocal exits remain unresolved. Dependencies are not assumed to preserve G-B, G-C, selector storage, or pointed-to memory.

Retained-capture behavior described above is supported by the represented value flow, not by an assumed dependency promise to preserve shared storage.

## Acceptance examples

These are conditional static examples, not executed tests. They assume reached dependencies return and required arithmetic and accesses are supported.

1. **Opening trace.** For D = 0xA35C, the eighteen opening halfword writes follow the specified order. Destination 128P receives D four times, then zero four times. Collapsing those writes into their final contents loses required trace information.

2. **Unequal seed evaluations.** If G-seed’s three evaluations yield one, two, and three, the six zero-write destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288.

3. **Equal seeds still require separate evaluations.** If all three yield one, the destinations are 64, 32, 1,048,576, 524,288, 1,048,576, and 524,288. Equal results do not eliminate evaluations.

4. **Null address and narrowing.** If P = 0 and zero-address writes are supported, all eighteen opening destinations are zero. Separately, P = 0x00000201 gives J = 0x0080 under the represented shift-and-narrowing behavior.

5. **Distinct G-B consumers.** If the three G-B reads yield one, two, and three, the first supplies word value 32; the second supplies bytes two and zero; the third supplies later destination 100,663,316. Substituting the second capture would incorrectly select 67,108,884.

6. **G-C base survives mutation.** If C-retained = 2, the later byte write targets address 19. After the five calls, the scaled word read targets address 128. If an aliasing byte write or dependency changes G-C to three, the required read address remains 128, not 192.

7. **Stable address does not freeze contents.** With C-retained = 2, if an intervening dependency changes the word at address 128 to seven, W is seven when that read occurs. The following computed word write stores seven at address 48.

8. **Write before third G-B capture.** If the write at 4W + 20 aliases G-B and its next read yields four, the retained destination for the later W write is 134,217,748, even if the second G-B capture was zero.

9. **Third destination remains retained.** If the third G-B read yields one, later dependency mutation of G-B does not itself change destination 33,554,452.

10. **Selector mutation.** Selector three selects address twenty. A later reread yielding seven selects address twenty-four rather than necessarily overwriting address twenty.

11. **Bit bounds.** The halfword extraction produces 0x8000 exactly when original bit twenty is set. Unsigned 0xFFFFFFFF shifted right by eighteen becomes 0x3FFF; shifting that result right by nineteen gives zero.

12. **First loop iteration differs.** A pre-loop shifted word of 0x00400000 supplies first internal loop byte one. Later corresponding loop writes supply zero, although selector destinations and call arguments may change.

## Uncertainties

The following remain **documented_only**:

- Complete machine-level calling convention and implicit interface.
- Exact shared-storage widths, overlaps, and address-space interpretation.
- Indirect dependency identities and contracts.
- Unspecified overflow, numeric-address conversion, byte order, alignment, and access-failure behavior.
- Concurrent mutation and read-triggered storage effects.
- Completeness and reachability of the represented control flow.
- Ownership, interrupt behavior, synchronization, and nonlocal exits.

These unknowns do not erase established capture boundaries. C-retained is obtained before its byte write and reused after five calls; W is read afterward; the third G-B capture follows the computed W write.

Initialization remains inferred intent, not an established operational purpose.

## Evidence

This contract uses the supplied static representation to distinguish access widths, ordered effects, separate shared evaluations, retained values, result propagation, and the unconditional terminal back edge.

The G-C timing is supported by a capture preceding the direct byte write, reuse of that capture for the scaled word read after five indirect calls, and no intervening G-C evaluation. The subsequent word write precedes the third G-B evaluation; its scaled destination is then retained across another five calls.

Embedded annotations about omitted regions and overlapping symbols are interpretation limitations, not independently verified execution facts. No dependency bodies or runtime observations were supplied. No runtime tests have been performed.
