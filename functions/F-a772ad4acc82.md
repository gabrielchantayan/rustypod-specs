<!-- Trusted provenance: F-a772ad4acc82; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-a772ad4acc82

## Purpose

F-a772ad4acc82 performs an ordered sequence of indirect calls, calculated-address memory accesses, and shared-state updates, then enters an unconditional active loop.

No application-level purpose is established. Repeated clearing and staged writes suggest initialization or control-state sequencing, but that is **inferred intent**, not an established reset, object-initialization, or service contract.

The behavior is an interaction trace rather than merely a final-memory result. Repeated stores, separate shared-state reads, values captured across calls, and refreshed byte selectors remain distinct in the supplied representation.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit body-level use is shown. |
| Second argument | 32 bits | No explicit body-level use is shown. |
| Third argument | 32-bit address representation, pointing to a 16-bit quantity | Used numerically in address calculations, call arguments, and narrowed store values. |
| Fourth argument | 16 bits | Supplies repeated values in the first direct-store group. |

The first two arguments are not proven irrelevant to dependencies because the initial indirect calls have incomplete calling-convention information.

The third argument is not established as an owned buffer, array, or record. Several destinations are multiples of its numeric address, not offsets within an ordinary contiguous object.

### Implicit inputs and preconditions

Execution also depends on incoming execution state used to form the first call target, an incoming register-sized quantity without a visible definition, dependency results, additional register outputs with incomplete producer contracts, and shared or calculated-address memory.

Every reached target must support the represented call or memory-access width. Address mappings, alignment requirements, executable targets, and compatible calling conventions are environmental prerequisites; no visible checks enforce them. A non-null third argument is insufficient.

### Outputs, errors, and ownership

No explicit return value or normal return path is shown. Reaching the terminal loop leads to indefinite execution if its calls and accesses continue completing.

Earlier execution may stop because a dependency does not return or a memory access fails. No error result, recovery branch, rollback, or exception-handling policy is established.

No direct allocation, release, or ownership transfer is shown. Dependency ownership effects remain unknown. Passing an address-like quantity does not establish borrowing, transfer, or eventual release.

## Behavior

### Numeric interpretation and shared-state labels

The representation distinguishes 8-bit, 16-bit, and 32-bit accesses. Narrowing retains low bits; no saturation or overflow reporting is visible. Unsigned right shifts zero-fill.

Arithmetic consequences below use a **conditional 32-bit bit-vector interpretation**: multiplication, addition, and left shifts retain their low 32 bits. Some represented left shifts have signed operands. Their exact behavior for negative operands or overflowing results remains **documented_only** without instruction-level evidence.

Paired dependency results expose low and high 32-bit components. This does not establish an application-level 64-bit return type. Byte order is unresolved.

The following descriptive labels identify shared locations, not semantic roles or non-aliasing guarantees:

- **Base global:** supplies the first shared-base clearing group.
- **Clearing global:** receives five explicit zero assignments.
- **Snapshot global:** receives two explicit zero assignments and supplies several separate captures.
- **Byte-base global:** supplies bases for later byte stores and a word-read address.
- **Shift-result global:** receives an unsigned dependency result shifted right by 18.

Complete declarations and access widths of these shared symbols are not supplied. Participation in 32-bit calculations does not independently establish their storage layouts.

### Entry calls and first halfword stores

Before the first direct store, the indirect-call prelude includes five result-producing calls whose results are shifted left by two and supplied to subsequent calls. Other calls receive twice the third argument’s numeric address and sixteen times an implicit incoming quantity.

Similar call shapes do not establish identical dependency identities or effects. Each later event requires earlier calls to return.

Let **P** denote the retained numeric third argument and **H** the fourth argument. The first direct-store group contains 18 ordered 16-bit writes:

| Portion | Destinations and supplied values |
|---|---|
| Opening writes | H at \(2P\), then the low 16 bits of \(P \ll 15\) at P. |
| First alternating pair | H at \(128P\), then the low 16 bits of \(P \ll 15\) at \(64P\). |
| Next three pairs | H at \(128P\), then the low 16 bits of \(P \ll 7\) at \(64P\). |
| Final four pairs | Zero at \(128P\), then the low 16 bits of \(P \ll 7\) at \(64P\). |

These are separate stores even when destinations or payloads coincide.

### Three Base-global reads

The next six zero-valued 16-bit stores do not use one established global snapshot.

Before the first store, three Base-global reads occur:

1. The first value is retained for the last four stores.
2. The second value determines the second store’s destination.
3. The third value determines the first store’s destination.

The destination sequence is:

| Store | Numeric destination |
|---:|---|
| 1 | 64 times the third read |
| 2 | 32 times the second read |
| 3 | 1,048,576 times the first read |
| 4 | 524,288 times the first read |
| 5 | 1,048,576 times the first read |
| 6 | 524,288 times the first read |

No call intervenes within this group. Nevertheless, equal read values require a stability assumption; asynchronous modification or device-read semantics are not excluded.

### Clearing and dependency-mediated halfword updates

The Clearing global receives zero at five separate points, with calls and stores between them. These writes do not establish a persistent zero invariant.

The halfword-update region interleaves indirect calls with 16-bit stores. Destinations include doubled bases, bases themselves, bases multiplied by 256, and bases plus displacements. Displacements may come from dependency results or from a base masked to 24 bits and shifted right by 14.

Several bases derive from high result components shifted left by 16. Under the conditional bit-vector interpretation, their low 16 bits are zero. Narrowing such a base directly, or after further left shifts by eight or ten, therefore supplies zero without eliminating the associated store.

Other payloads include truncated dependency results and a masked, right-shifted quantity subsequently shifted left by 15 and narrowed to 16 bits. Some groups repeatedly write at a dependency-produced address and twice that address. Other addresses use additional register outputs whose complete production contracts are unresolved.

One group explicitly derives its address quantities from zero and performs twelve zero-valued 16-bit stores at numeric address zero under the represented dataflow. Null-address avoidance is not part of the visible behavior.

### Byte-selected destinations and word accesses

A substantial region reads unsigned bytes from calculated addresses and uses each byte’s numeric value plus 17 as an 8-bit store destination.

A selector in the range 0–255 therefore selects absolute numeric address 17–272. It is not an established pointer load or object-relative field index.

Payloads include zero, narrowed dependency-derived values, low bytes of separately read 32-bit words, and narrowed unsigned high portions. Selector-source addresses include doubled or quadrupled quantities plus one, and larger scaled quantities plus one, often using factors of 1,024 or 2,048.

When a word read and selector read contribute to the same displayed assignment, both precede the store. Their relative machine ordering is not independently established.

Calls separate many updates. A selector read after intervening calls is a fresh read, even if its source address matches an earlier read.

Word stores often use displacement 20, but the underlying bases have different scales, including four, eight, sixteen, and 512. No uniform record layout follows. Later local relationships also include word reads at offsets zero and four, an address passed at offset 12, and a direct byte store at offset 28.

### Two direct paired-byte groups

These groups use calculated bases directly, rather than selector-byte values as destinations.

**First pair.** A 32-bit memory value is multiplied by 1,024, and the low byte of that scaled quantity is captured. A separate word read supplies the pair’s base. After intervening calls, two 8-bit stores supply the captured byte:

- First at the captured base plus 17.
- Then at the same base plus one, without an intervening call.

Under the conditional bit-vector interpretation, the captured byte is zero because multiplication by 1,024 clears the low eight bits.

**Second pair.** Its payload and base have distinct dependency-result sources:

- An earlier indirect call returns a captured 32-bit result, denoted **R**. That result determines the destination of a preceding word store at \(4R+20\).
- R remains the operand used to form the second pair’s byte payload: the low eight bits of \(R \ll 3\).
- A later indirect call returns a separate result, denoted **S**. The second pair’s base is \(128S\).

After further calls, the second pair writes the captured byte first at \(128S+17\), then at \(128S+1\), with no call between those stores.

The second payload is dependency-derived, not a fixed constant. Under the stated interpretation, it depends on the low five bits of R and ranges over multiples of eight from zero through 248. Neither the later result S nor the result obtained immediately before the pair replaces the captured payload.

Both pairs contain two distinct direct writes. Neither pair performs a fresh payload read at its store sites.

### Snapshot-global chronology

The Snapshot global is first assigned zero after the halfword-update region. Later reads have distinct capture relationships:

- **First capture:** follows a word store and precedes a call sequence. Its value, shifted left by five, later supplies a word store at four times a subsequent dependency result plus 20.
- **Second zero assignment and capture:** the global is assigned zero again. Calls and a zero-valued word store precede another capture. This captured value supplies a low-byte update at the Byte-base global plus 17, call arguments shifted left by two and right by six, and a later byte payload shifted right by 22.
- **Subsequent fresh read:** after those updates and additional calls, another Snapshot-global read determines an address base by multiplication by 33,554,432. Calls intervene before the eventual word store at that captured base plus 20.

The last store’s payload is a word read using 64 times a captured Byte-base-global value. That payload is also stored earlier at four times its own value plus 20.

An earlier zero assignment does not establish that later captures are zero: calls or aliases may change storage. Conversely, a captured value’s downstream consumers do not become fresh global reads merely because calls intervene.

The Byte-base global is itself read at multiple separate points. Those reads must not be merged without a stability assumption.

### Literal byte writes and address-68 reads

A retained calculated base receives literal byte values at displacement 17:

1. An 8-bit store supplies 8.
2. A 32-bit read from absolute numeric address 68 supplies an indirect-call argument, alongside arguments derived from a previously read word shifted left by ten.
3. Additional calls execute.
4. An 8-bit store to the same base plus 17 supplies 5.
5. A separate 32-bit read from absolute address 68 supplies another call, alongside a newly obtained result shifted left by two.

The reads are distinct and need not agree.

Much later, a third absolute-address-68 word read supplies a store at eight times a dependency result plus 20.

That dependency result also produces a displacement by masking to 30 bits and shifting right by 20. After intervening calls, a word is read at this displacement plus 68 and stored at four times a later result plus 20.

The derived-address read remains separate even when its displacement is zero. All four operations read memory contents; none merely supplies the constant 68.

### Final shared-state update and terminal loop

The Shift-result global receives an unsigned 32-bit dependency result shifted right by 18, giving a supplied value from zero through 16,383. Later preservation is not guaranteed.

Subsequent activity includes fresh selectors from absolute address one, word stores involving additional register outputs, and repeated result-scaled word stores.

Immediately before the loop, a dependency result shifted left by two is retained. A byte read from absolute address one selects a destination at its value plus 17, where the retained quantity’s low byte is written.

Each completed loop iteration contains ten indirect calls and one fresh selector read from absolute address one:

- The first five calls precede the fresh selector read.
- The selector chooses an 8-bit store destination at its value plus 17.
- The payload is the retained high-part quantity shifted right by 22 and narrowed to eight bits.
- After the remaining calls, a new result shifted left by two becomes an argument for the next iteration.
- The retained quantity supplying the high-part byte store is set to zero.

Consequently, the first loop high-part payload may be nonzero; every subsequent completed iteration supplies zero for that particular store. Each refreshed selector also contributes to the next iteration’s call arguments.

No visible exit, sleep, or blocking-wait contract is present.

## Side effects

Established direct effects comprise width-specific memory reads and writes, separate shared-state accesses, and indirect calls with unresolved effects.

Significant ordering includes repeated halfword writes, three Base-global reads before their store group, captured values consumed after calls, fresh selector reads, both stores in each direct byte pair, and literal-8 and literal-5 writes separated by calls.

For the second direct byte pair, payload provenance and base provenance are independent: the earlier result R supplies the narrowed shifted byte, while the later result S supplies the scaled base. Replacing the payload with a constant or deriving it from S changes that dataflow.

Calculated addresses may alias each other, shared storage, or dependency-accessed memory. No non-aliasing guarantee is established.

Earlier effects may remain observable if a later access fails or a call does not return. No transaction or rollback boundary is visible.

Thread safety, reentrancy, access atomicity, device ordering, and dependency ownership effects remain **documented_only**.

## Dependencies

The supplied identity mapping resolves only **F-a772ad4acc82**. No outbound indirect call has an independently resolved opaque function ID. Dependency identities therefore remain unresolved rather than receiving invented IDs.

Visible call-site roles include accepting zero-valued argument groups, consuming shifted values and memory-read payloads, and producing address-sized or paired results.

Unknown contracts include target identity, complete calling convention, register preservation, memory and global effects, ownership, failure behavior, and termination.

Captured-value relationships describe the supplied static dataflow. They are not independently verified preservation guarantees for unknown callees.

## Acceptance examples

These are conditional static criteria, not executed tests. Each assumes the relevant calls return, accesses complete, and the stated arithmetic interpretation applies.

### Early truncation and repetition

For P equal to 2 and H equal to 0xABCD:

- Address 4 receives 0xABCD before address 2 receives zero.
- Address 256 receives 0xABCD four times, then zero four times.
- Address 128 receives zero in its first paired write, then 0x0100 seven times.

For P equal to zero, all 18 stores target address zero. Adding a null check changes the represented behavior.

### Unequal Base-global reads

If the three reads yield 1, 2, and 3, the six zero-halfword destinations are, in order:

192; 64; 1,048,576; 524,288; 1,048,576; 524,288.

One shared snapshot cannot produce this trace.

### Captured versus fresh shared values

If the first Snapshot-global capture yields 3 and a later call changes the global to 9, the downstream shifted word-store payload remains 96.

If the later fresh address-producing read yields 2, its separate destination is 67,108,884, independently of the earlier captures.

### Byte destinations and paired writes

A selector of 255 selects absolute destination 272.

For the first direct pair, a captured base of 0x1000 requires zero-byte writes at 0x1011 and then 0x1001 under bit-vector arithmetic.

For the second pair, let S equal 32, giving base 0x1000:

| Earlier captured result R | Required byte at 0x1011, then 0x1001 |
|---:|---:|
| 0 | 0 |
| 1 | 8 |
| 31 | 248 |
| 32 | 0 |

Changing S changes the pair’s destinations, not its payload when R is held fixed. Changing later call results does not replace the already captured byte.

### Literal writes and address-68 contents

Distinct values returned by successive absolute-address-68 reads independently feed their respective consumers. The first two feed calls; the third feeds a later word store. The literal-8 write precedes the first read, and the literal-5 write separates the first two reads.

### Non-returning tail

If the pre-loop shifted quantity is 0x04000000, the first loop high-part byte payload is 16. Subsequent iterations supply zero for that store, continue calling dependencies, and read the selector afresh. No normal return follows.

## Uncertainties

The following remain **documented_only**:

- Application purpose and domain-level success.
- Completeness and authenticity of the represented control flow.
- Exact negative-operand and overflowing signed-shift semantics.
- Dependency identities and complete contracts.
- Shared-symbol declarations, access widths, overlap, and stability.
- Byte order, alignment, address mapping, and device semantics.
- Relative ordering of independent reads within compound expressions.
- Valid standalone entry state.
- Ownership, concurrency, atomicity, and recovery guarantees.

These unknowns do not justify replacing the second pair’s captured dependency-derived payload with a constant, merging distinct reads, or removing repeated and low-address stores.

## Evidence

**Established static evidence:** The supplied representation shows four explicit arguments, indirect calls, width-specific memory operations, separate shared-state captures, two direct paired-byte groups, literal byte updates, distinct address-68 consumers, and an unconditional terminal loop.

For the second direct pair, the relevant earlier dependency result determines a preceding word-store destination and remains the operand of the payload’s left shift by three. A later dependency result independently supplies the base multiplied by 128. This establishes distinct payload and address dependencies, not a fixed byte value.

**Inferred intent:** Repeated clearing and staged writes may implement initialization or control sequencing. No domain-specific purpose is established.

**Limitations:** Supplied notices report omitted unreachable regions and overlapping storage symbols. They constrain confidence in completeness and aliasing without proving runtime behavior.

No tools, external implementation access, instruction-level validation, or runtime tests were used. Acceptance examples are conditional arithmetic and ordering consequences of the supplied static representation.
