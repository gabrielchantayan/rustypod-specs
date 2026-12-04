<!-- Trusted provenance: F-c4fb084dfdd6; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-c4fb084dfdd6

## Purpose

F-c4fb084dfdd6 performs an extended sequence of unresolved dependency calls, computed-address memory accesses, and shared-state updates, then enters an unconditional loop.

No application-level purpose is established. The visible operations do not justify identifying the routine as initialization, reset, device configuration, or ordinary buffer processing. Repeated zero writes establish individual write events, not a named protocol or persistent cleared state.

This contract describes the supplied static representation. Each operation is conditional on execution reaching it and preceding calls and accesses completing. It distinguishes established access and value relationships from unresolved execution semantics. No runtime tests have been performed.

## Interface

### Explicit inputs

The represented interface has four positional inputs and no declared return value.

| Input | Represented width or shape | Visible role |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the represented body. |
| Second | 32-bit opaque value | No explicit use in the represented body. |
| Third | Address represented as a pointer to 16-bit storage | Retained, supplied in transformed form to dependencies, and used numerically to derive destinations and stored values. |
| Fourth | 16-bit opaque value | Written repeatedly to destinations derived from the third input. |

The absence of explicit uses for the first two inputs does not prove that unresolved dependencies cannot observe their incoming machine representations.

The third input has no visible length, bounds, allocation, or object-layout contract. Its address is multiplied and shifted; these operations are not ordinary movement through a validated array. No direct read of its pointed-to halfword is established in the concentrated input-derived write sequence.

### Additional inputs

Behavior also depends on:

- Incoming control-related state used to construct the first call target.
- An incoming 8-bit value used by early stores.
- Dependency results, including represented 64-bit results and secondary machine outputs.
- Shared storage and memory at computed addresses.
- Byte observations at numeric address 1 and word observations at numeric address 68.

The four explicit inputs therefore do not define a self-contained invocation.

### Completion, errors, and ownership

There is no represented success result, failure result, or completed output object. If execution reaches the terminal loop and its calls and accesses continue completing, the routine does not return normally.

No validation, graceful error return, exception handler, rollback, allocation, release, or ownership transfer is established. Dependencies may have additional effects, including non-return and memory-management effects; none may be assumed absent.

Normal progress requires an environment supporting every reached call target and memory access. Accessibility of the third input alone is insufficient.

## Behavior

### Arithmetic and storage vocabulary

Byte, halfword, and word accesses mean 8-, 16-, and 32-bit accesses respectively. Address offsets are measured in bytes. Multiplying an address means multiplying its numeric representation, not advancing by that many elements.

Narrow stores retain the low destination-width bits. Explicit unsigned right shifts insert zeros. Represented 64-bit results are sometimes separated into low and high 32-bit components.

Where stated, a **32-bit bit-vector interpretation** treats arithmetic as retaining the low 32 bits. This supports conditional arithmetic conclusions but does not settle the execution semantics of every represented signed shift, signed multiplication, or pointer conversion.

The following neutral labels identify observations without assigning application meaning:

| Label | Storage or access family |
|---|---|
| **S1** | Early shared 32-bit word observed for the conditional call sequence. |
| **S2** | Shared 32-bit address-scaling value observed before the first shared-derived halfword-clearing sequence. |
| **S3** | Shared word repeatedly assigned zero during halfword-processing regions. |
| **S4** | Shared address-selector storage observed during later byte-selection sequences. Its declaration and exact width are not supplied. |
| **S5** | Shared word assigned an early shift-derived value, subsequently read for stored data, later assigned zero, and read again for data and destination construction. |
| **S6** | 32-bit storage at numeric address 68. |
| **S7** | Shared storage receiving a call result shifted unsigned-right by 18. |

These labels do not establish independent allocations or non-overlap. Explicit selector-byte reads from computed addresses are separate observations from S4 unless an actual alias is established.

### Early calls and conditional execution

The opening region contains many ordered dependency invocations. Results are repeatedly transformed, commonly by left shifts of 2 or 14 bits, and supplied to later calls. Some calls receive both an unshifted result and its shifted form; others receive duplicated transformed operands.

Several byte stores use destinations formed by shifting call results left by 3. A later byte store uses a left shift of 23. Their stored byte comes from incoming machine state, not a validated input buffer.

The conditional region has an important observation boundary:

- A dependency produces an unsigned 32-bit result.
- S1 is read and its value retained.
- The incoming byte is stored at the destination derived from that result shifted left by 3.
- The low 30 bits of the result determine whether an additional call sequence runs.

Thus the S1 observation precedes the associated byte store, and both precede the conditional calls. Even if that store aliases S1, the branch’s later argument uses the retained earlier observation.

The additional sequence runs when the low 30 bits are zero. It includes calls before the retained S1 value, shifted left by 2, is supplied to a dependency. Those intervening calls do not turn that argument into a fresh S1 read.

The two highest result bits do not affect this predicate. Neither branch is established as an error path. Both eventually join the subsequent call sequence.

### Input-derived halfword writes

After the early calls, two dependencies receive transformed versions of the retained third-input address. Additional calls intervene before the direct writes. No replacement of that retained numeric address is represented.

Let **A** denote that address and **H** the fourth input. The direct write sequence has these properties:

- A halfword containing H is written at twice A.
- A halfword containing the low 16 bits of A shifted left by 15 is written at A.
- Eight pairs of writes follow, each targeting 128 times A and then 64 times A.
- The first four writes at 128 times A contain H; the final four contain zero.
- The first companion write at 64 times A contains the earlier 15-bit-shift-derived value.
- The remaining seven companion writes contain the low 16 bits of A shifted left by 7.

These are ordered write events, not merely final memory contents. Aliasing or device semantics can make repetitions significant.

### Shared scaling, clearing, and computed halfwords

Following those input-derived writes, S2 is observed. Its retained value supplies halfword destinations in this order: 64 times the value, 32 times the value, then alternating destinations at 1,048,576 times and 524,288 times the value, with each of the latter destinations written twice. All six stores contain zero.

No dependency call intervenes within that group. S2 is not re-observed between its stores.

S3 is then assigned zero. Further zero assignments to S3 occur between dependency sequences and computed halfword operations. Each assignment establishes the value at its own write event only; intervening calls and potentially aliasing writes prevent a persistent-zero guarantee.

Subsequent regions use dependency outputs, including high halves of 64-bit results, to derive halfword bases. Access patterns include:

- Twice a computed base.
- A base plus an offset obtained from its low 24 bits shifted unsigned-right by 14.
- 256 times a computed base.
- A dependency result plus 256 times a computed base.
- Repeated stores at an apparently unchanged destination.

Some bases are formed by shifting 32-bit quantities left by 16. Under the bit-vector interpretation, these bases have zero low 16 bits. Further shifts and narrowing therefore yield some zero halfword values and some zero destinations. The contract does not replace these results with presumed intended nonzero addresses.

A later group explicitly establishes zero arithmetic operands, passes related values through intervening call sequences without a represented replacement, and performs repeated halfword stores whose destinations reduce to numeric address zero under that value flow.

Other halfword destinations use separately represented secondary dependency outputs. Those outputs are genuine unknown inputs, not assumed copies of primary results.

### S5 initialization and retained-data observation

After the secondary-output halfword groups, S5 receives an unsigned-right-shift/left-shift-derived value: a represented zero unsigned 32-bit operand is shifted right by 23 and then left by 26. The assigned value is therefore zero in the displayed value flow. A related selector-base calculation also reduces to zero.

This early zero assignment does not determine subsequent S5 observations.

Much later, after numerous calls and computed writes, a derived 32-bit value is stored at a destination based on a dependency result plus byte offset 20. **S5 is then read before the next intervening dependency sequence.**

The retained S5 observation is subsequently shifted left by 5 and written as a word at four times a later dependency result plus 20. Calls between the observation and store may change S5, but that store uses the retained observation rather than a fresh read.

### Byte selectors and partial layouts

The large later region repeatedly reads unsigned selector bytes and stores through addresses obtained by adding 17 to their numeric values. Such a byte-selected destination lies between numeric addresses 17 and 272 inclusive.

Selector sources include:

- Numeric address 1.
- Computed bases plus 1.
- Addresses obtained by multiplying previously observed selectors or dependency outputs, then adding 1.
- Shared selector storage S4 at specifically represented observation points.

A common pattern writes a low byte, performs unresolved calls, reads a selector again, and writes zero or extracted upper bits through the newly selected destination. A later store is not necessarily restoration of the earlier destination. Neither selectors nor pointed-to words are presumed stable across calls.

Visible word accesses frequently use byte offset 20 from computed numeric bases. Values include zero, scaled dependency results, previously observed words, selectors, and derived addresses. This repeated offset establishes an access relationship, not a complete structure definition.

Record-shaped accesses include word reads at offsets 0 and 4 and supplying the address at offset 12 to a dependency. The first word may determine a selector-source address; the second supplies stored data and transformed arguments. No total record size or ownership is established.

Other direct byte accesses occur at offsets 1, 17, and 28 from computed bases.

### Separate observations of S6

S6 participates in several distinct memory observations.

In one region, a byte at offset 17 from a retained computed base is assigned 8. S6 is then read as an argument to a dependency. After that call and further unresolved calls, the same offset-17 byte is assigned 5, and **S6 is read again** as an argument to another dependency.

The two arguments need not match. The first call, later calls, or intervening writes may modify numeric address 68. Neither read may be replaced by the other.

Later, S6 is read again to supply a word store at eight times a fresh unsigned dependency result plus 20. After intervening calls, another word is read at numeric address 68 plus an extracted offset. That offset is the unsigned result’s low 30 bits shifted right by 20, ranging from 0 to 1,023. The resulting read starts between addresses 68 and 1,091 inclusive.

Even when the offset is zero, this later read is a new observation, not reuse of the earlier S6 value.

### Late S5 and S4 lifecycle

The late shared-state sequence preserves several separate observation boundaries:

1. S5 is assigned zero.
2. Unresolved calls run, followed by a computed word store of zero.
3. S5 is read again and retained.
4. Further calls run before a fresh S4 observation selects a byte destination at its numeric value plus 17. The stored byte is the low byte of the retained S5 observation.
5. After more calls, S4 is observed again. Its current numeric value selects another destination plus 17, receiving the low byte of the retained S5 observation shifted unsigned-right by 22.

Neither S4 observation is replaced by the other. Unlike explicit byte-selector accesses, S4’s missing declaration prevents an unconditional 0–255 bound.

After another call sequence, the retained second S4 observation, multiplied by 64, supplies the address of a word read. That word’s value is stored at four times itself plus 20.

**S5 is then observed yet again**, after that potentially aliasing store. This new observation is multiplied by 33,554,432 to construct a destination base. Unresolved calls intervene before the previously read word is stored at that retained base plus 20.

Consequently, the destination cannot be fixed at numeric address 20 merely because S5 was earlier assigned zero. Under a 32-bit bit-vector interpretation, the scaling retains only the low seven bits of this fresh S5 observation.

S7 later receives a fresh unsigned 32-bit dependency result shifted right by 18. The assigned numeric value is between 0 and 16,383 inclusive. This is an assignment-time bound, not a guarantee of subsequent contents.

### Terminal preparation and loop

The final preparation preserves the call-to-read boundary:

- The indexing operand has been established as zero.
- The final pre-loop dependency result is obtained and shifted left by 2.
- Only **after that call and transformation** is the selector byte read from numeric address 1.
- The shifted result’s low byte is written at the observed selector plus 17.
- That shifted result is retained for the first extraction-based loop store.

The dependency may modify address 1. Reading the selector before it would change the specified observation order.

Each iteration starts with a dependency call receiving the current shifted result and the retained selector shifted left by 18. Further calls occur before a **fresh** selector-byte read from numeric address 1.

That fresh selector chooses the destination plus 17 for a byte extracted by unsigned-right shift of 22. In the first iteration, extraction uses the initial retained shifted result. At the iteration’s end, the extraction operand is explicitly replaced with zero.

A separate fresh dependency result, shifted left by 2, becomes an argument for the next iteration. It does not replenish the cleared extraction operand. Subsequent extraction-based stores therefore contain zero under the represented value flow, while destinations continue to depend on fresh selector observations.

There is no visible exit, timeout, cancellation check, or finite iteration count.

## Side effects

Established direct effects include computed-address byte, halfword, and word writes; shared-state assignments and observations; low-address memory reads; and indefinite calls and byte stores after loop entry.

Writes are not transactional. No rollback, synchronization, atomicity, or durable restoration is established. Earlier effects may remain if a later operation fails.

Storage labels and computed regions may alias, including across access widths. The supplied overlap warning prevents treating differently named storage as necessarily independent. Endianness and overlap consequences remain unresolved.

Dependency effects are additional. Reentrancy, thread safety, idempotence, and safe repeated invocation are not established.

## Dependencies

Only F-c4fb084dfdd6 has an authoritative opaque identity in the supplied map.

**F-unknown-001** denotes the unresolved call boundary collectively for documentation. It does not assert that call sites share a target or contract.

Visible calls have zero through four explicit operands. Results are interpreted as 32-bit values, 64-bit values, or secondary machine outputs. Complete calling conventions, hidden arguments, global preservation, ownership effects, exceptions, and termination behavior are **documented_only** unknowns.

No dependency may be treated as pure or memory-preserving without additional evidence.

## Acceptance examples

These are conditional static examples, not executed tests.

- **Branch and early observation:** Results 0, 1,073,741,824, 2,147,483,648, and 3,221,225,472 select the additional branch; result 1 does not. S1 is observed before the associated byte store in either case.
- **Repeated input writes:** If the fourth input is 48,879, each designated input-preserving halfword store contains that pattern. Later zero stores remain separate required events.
- **Unsigned selector:** An explicit selector-byte observation of 255 selects numeric address 272, not a sign-extended negative destination.
- **Changed selector:** Observations 3 and 7 select addresses 20 and 24 respectively, even if the later store appears to clear an earlier write.
- **Separate S6 arguments:** If S6 contains 12 at the first argument observation and an intervening dependency changes it to 29, the later argument observation supplies 29.
- **Retained S5 data:** If the earlier retained-data observation of S5 is 3, its later shift-by-5 word store contains 96 under defined arithmetic, even if S5 subsequently changes.
- **Fresh S5 destination:** Under the bit-vector interpretation, a final S5 observation of 1 selects destination 33,554,452 for the retained-word store. An earlier zero assignment does not select address 20 instead.
- **Pre-loop mutation:** If the final pre-loop dependency changes address 1 from 3 to 7 and nothing changes it before the read, the preparation store targets address 24.
- **Loop progression:** If the initial shifted result is 4,194,304, the first extraction-based loop store contains 1. Later stores at that point contain zero; fresh selectors still determine their destinations.
- **Unsupported access:** No graceful return or rollback is promised if a computed address is inaccessible.

## Uncertainties

The following remain **documented_only**:

- Application purpose and any device protocol.
- Fidelity and completeness of the supplied representation, including omitted control-flow regions.
- Actual pointer width, ABI, signed-overflow rules, and signed-shift semantics.
- Exact declarations and overlap of shared storage, particularly S4.
- Endianness, alignment behavior, and memory-map permissions.
- Whether low-address accesses correspond to executable behavior in the intended environment.
- Valid input ranges and external initialization requirements.
- Dependency identities, effects, ownership, and termination.
- Complete object layouts.

No inferred application intent is promoted to a requirement.

## Evidence

The established portions derive solely from static inspection of the supplied representation: explicit widths, access ordering, branch mask, repeated stores, separate shared-state observations, result transformations, and unconditional terminal control flow.

Warnings concerning omitted regions and overlapping storage limit confidence; they do not establish intended behavior. No dependency implementation, caller contract, executable memory map, or runtime observation was supplied.

No runtime tests have been performed.
