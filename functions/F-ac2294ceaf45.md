<!-- Trusted provenance: F-ac2294ceaf45; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ac2294ceaf45

## Purpose

F-ac2294ceaf45 performs an ordered sequence of indirect calls, shared-state accesses, and byte-, halfword-, and word-sized memory updates. It ends in an unconditional repeating call-and-write cycle. The supplied representation contains no normal return path.

Its observable behavior includes numerical scaling of addresses, repeated writes to potentially aliased locations, independent observations of shared storage, and forwarding of dependency results through later calls and stores.

**[INFERENCE]** Repeated clearing and staged programming are consistent with initialization or state programming. No particular device, protocol, subsystem, or application purpose is established.

This contract describes the supplied static representation. It does not establish that the recovered interface or control flow faithfully reproduces the executable.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the visible body. |
| Second argument | 32 bits | No explicit use in the visible body. |
| Third argument | 32-bit address representation | Halfword destination, numerically scaled address source, and source of narrowed stored values. |
| Fourth argument | 16 bits | Repeated opening halfword-store value. |

The third argument does not establish an array or buffer. Multiplication of its numerical address by 64 or 128 forms separate numerical destinations, not offsets relative to that argument.

### Implicit inputs

The visible behavior also requires:

- An incoming control-address value used in constructing the first indirect-call target.
- An incoming register-sized quantity shifted left by four for the first call.
- An incoming 16-bit quantity shifted left by five for early halfword stores.
- Shared-storage observations, including multiple reads of the same shared location.
- Byte selectors and 32-bit values read from computed and fixed numerical addresses.
- Primary, split 64-bit, and secondary dependency-result channels.

The four explicit arguments are insufficient to define a standalone invocation.

### Outputs and preconditions

There is no explicit scalar output. Observable outputs consist of memory effects and dependency interactions.

To reach any particular event, all preceding accesses must succeed and all preceding dependencies must return. Address validity, alignment, and access permissions are environmental preconditions; no checks enforcing them appear.

If execution continues successfully through the visible body, it enters the terminal cycle and does not return. A fault, nonreturning dependency, or external interruption may stop progress. No recovery or error-reporting path is established.

### Widths and arithmetic

The representation distinguishes 8-bit byte accesses, 16-bit halfword stores, 32-bit word accesses and ordinary address calculations, and selected 64-bit dependency results. The latter are separated into low and high 32-bit portions.

Narrow stores retain only the destination width’s low-order bits. Byte selectors are unsigned and widened before addition.

Where arithmetic identities depend on fixed-width wrapping, this contract states a **conditional 32-bit bit-vector interpretation**. Exact executable treatment of signed-shift overflow, address overflow, integer/address conversion, endianness, and unaligned access remains **documented_only**.

## Behavior

### Ordering and observation boundaries

Direct accesses and calls follow the represented order. Repeated stores remain separate events even when their addresses and values agree. Aliasing does not authorize their removal.

Each dependency call is an observation boundary. No dependency is established to preserve shared storage, selectors, previously written memory, or ownership. Conversely, an explicitly captured value remains the value subsequently used by the visible body; later memory changes do not turn that use into a reread.

The following storage descriptions are behavioral labels, not assertions about symbol names, physical separation, or subsystem meaning:

- **Shared base:** the 32-bit quantity read three times immediately after the opening stores.
- **Clearing state:** the shared location repeatedly assigned zero.
- **Staged state:** a shared location first assigned zero before the long byte/word region, then read and cleared later.
- **Direct-base state:** shared storage whose observed value directly supplies certain byte-write bases.
- **Reduced-result state:** shared storage receiving a dependency result shifted right by 18.

Their aliasing and, except for explicitly represented word accesses, exact underlying storage widths are unresolved.

### Opening calls and halfword stores

Let \(P\) be the third argument’s numerical address, \(V\) the fourth argument, and \(H\) the low 16 bits of the implicit 16-bit quantity shifted left by five.

Four indirect calls precede the first direct store:

1. A call supplied with \(2P\) and the implicit register-sized quantity shifted left by four.
2. A call with no explicit arguments.
3. A call supplied with \(2P\) twice.
4. A call with no explicit arguments.

The following eighteen halfword stores have no intervening calls:

| Store order | Destination | Value |
|---:|---|---|
| 1 | \(2P\) | \(V\) |
| 2 | \(P\) | \(H\) |
| 3 | \(128P\) | \(V\) |
| 4 | \(64P\) | \(H\) |
| 5–10 | Three pairs: \(128P\), then \(64P\) | \(V\), then low 16 bits of \(128P\) |
| 11–18 | Four pairs: \(128P\), then \(64P\) | Zero, then low 16 bits of \(128P\) |

No destination-distinctness guarantee is established.

### Three shared-base observations before clearing

After the opening stores, the representation reads the shared base **three times before the first subsequent store**. Denote their values, in read order, by \(B_1\), \(B_2\), and \(B_3\).

- The first observation supplies the last four destinations.
- The second observation supplies the second destination.
- The third observation supplies the first destination.

Six consecutive zero-valued halfword stores then target, in order:

1. \(64B_3\).
2. \(32B_2\).
3. \(1{,}048{,}576B_1\).
4. \(524{,}288B_1\).
5. \(1{,}048{,}576B_1\), again.
6. \(524{,}288B_1\), again.

There are no intervening calls in these three reads and six stores. Nevertheless, the reads are distinct observations; equal results are not guaranteed by the representation. The simpler description using one common base applies only when all three observations agree.

The clearing state is then assigned zero. Later call groups repeatedly clear it again. Those writes establish individual clearing events, not a guarantee that dependencies leave the state zero.

### Dependency-driven halfword region

Subsequent call groups pass zero values, shifted results, and both halves of selected 64-bit results. The high halves contribute to later address construction; they are not generally discardable.

Halfword destinations include:

- Twice a dependency-derived address.
- A derived address plus its low 24 bits shifted right by 14.
- A derived address itself.
- A derived address scaled by 256.
- That scaled address plus a separately returned displacement.

The order includes repeated writes to the same destination before another call. Values include zero, retained halfwords, narrowed shifted addresses, and narrowed dependency results.

Under the conditional 32-bit bit-vector interpretation, an address formed by shifting a value left by 16 has zero low 16 bits. Shifting it left by a further eight or ten and narrowing to a halfword therefore produces zero.

Another stored halfword is formed by masking to 30 bits, shifting right by 20, then shifting left by 15. Narrowing retains only the extracted field’s least-significant bit, in bit 15; it does not retain the full field.

A later subsection performs additional halfword updates through derived addresses, followed by another clearing-state write.

### Zero-derived and secondary-result destinations

The representation next establishes zero-valued address-building quantities. After intervening calls, twelve consecutive halfword stores have destinations and values that all evaluate to zero. No call separates those twelve stores.

Later calls supply additional halfword destinations through primary and secondary result channels. Writes occur at those addresses and at twice their numerical values. Several zeroing pairs repeat.

No zero-address rejection, bounds check, allocation check, or special handling of low numerical addresses appears.

At the end of this subsection, the staged state is assigned zero. This is its first visible assignment, substantially earlier than its later explicit clearing.

### Byte-selected updates and word layout relationships

The long following region alternates call groups with byte-selected writes and word updates.

A byte selector is read from a computed address, widened unsigned, and used as a numerical destination base. Adding 17 yields a destination between 17 and 272 inclusive. Stored bytes include zero, low bytes of word reads, narrowed shifted results, and values extracted beginning at bit 22.

Selectors are frequently reread after calls. Other selector values are explicitly retained and forwarded to later calls or used in later address calculations. These are different behaviors.

Word updates commonly target a computed base plus 20. Their scales include four, eight, sixteen, and larger powers of two; these relationships do not establish a single record layout or array stride.

Additional established relationships include:

- Paired byte writes at base plus 17 and base plus 1.
- Word reads at a computed base and four bytes beyond it.
- Passing an address twelve bytes beyond such a base to dependencies.
- A byte store at a computed base plus 28.
- Reading selector storage again after calls rather than retaining its earlier contents.

For assignments containing both a word read and selector read, both precede the resulting byte write. A finer operand-read order is not established merely by the assignment notation.

### Early staged-state capture

After paired byte updates and a dependency-driven word store, the function reads the staged state. Call this observation \(S_1\).

It then executes intervening call groups before storing \(S_1\) shifted left by five into a dependency-selected word destination with displacement 20.

The earlier zero assignment does not prove \(S_1=0\): many calls and memory updates intervene. Likewise, changing the staged state after this capture does not change the captured value used for that store.

### Direct-base observations before the late clearing

During the long byte-update region, the function reads the direct-base state. Call this observation \(G_1\).

It writes zero directly at \(G_1+17\). This is not a byte-selected destination: no byte load through \(G_1\) chooses this particular address.

Later calls receive values derived from \(G_1\), including \(G_1\) shifted left by two. A later byte read at \(2G_1+1\) supplies a selector for another zero-valued byte write at selector plus 17. That selector load uses the captured \(G_1\), not a new direct-base-state observation.

Other call groups and computed memory updates follow before the late staged-state clearing described below.

### Independent word observations at numerical address 68

An earlier dependency-derived base is retained across several call groups. The function reads a word at that base and shifts the value left by ten to obtain a retained call argument. It then writes byte value 8 at that base plus 17.

Three separate word reads occur at numerical address 68 over the remaining execution:

1. **First fixed-address read:** after the byte value 8 is stored, a 32-bit read at address 68 supplies the middle argument of a three-argument call. The other two arguments are the retained shifted word. This call begins a five-call group.
2. **Second fixed-address read:** after that group, byte value 5 is stored at the same retained base plus 17. A fresh 32-bit read at address 68 supplies an argument to a second five-call group. Its other explicit argument is a newly returned value shifted left by two.
3. **Third fixed-address read:** substantially later, after the late shared-state and byte-update work, another independent 32-bit read at address 68 supplies the value stored at eight times a fresh dependency result plus 20.

The first two reads are not one retained input. The third is not a reuse of either earlier value.

For the third store, let \(R\) denote that fresh dependency result interpreted as 32 bits. The function retains \(4R\) and derives
\[
T=(R\mathbin{\&}(2^{30}-1))\mathbin{\text{ shifted right by }}20.
\]
Thus \(T\) lies between 0 and 1,023.

After another five-call group, a word is read at **\(T+68\)** and stored at four times that group’s final result plus 20. This is a computed-address observation, distinct from the three fixed-address reads. It addresses 68 only when \(T=0\), and even then remains a separate later read.

### Late staged-state clearing and distinct direct bases

Later, the staged state is explicitly assigned zero again. The following observations remain separate:

1. Five calls occur, followed by a zero-valued word store at a dependency-selected address with displacement 20.
2. The staged state is read; call this captured value \(S_2\).
3. Another five-call group occurs.
4. The direct-base state is read afresh; call this \(G_2\). The low byte of \(S_2\) is written directly at \(G_2+17\).
5. Further calls occur, including forwarding values derived from \(S_2\).
6. The direct-base state is read again; call this \(G_3\). The low byte of \(S_2\) shifted right by 22 is written at \(G_3+17\).
7. Another five-call group occurs.
8. A word is read at \(64G_3\). Call that word \(W\). It is stored at \(4W+20\).
9. The staged state is read again; call this \(S_3\). Its value supplies an address base scaled by 33,554,432.
10. After another five-call group, the retained \(W\) is stored at \(33{,}554{,}432S_3+20\).

The word read at \(64G_3\) uses the captured third direct-base observation, not \(G_1\), not \(G_2\), and not a fresh read of the shared base. The last store similarly uses captured \(S_3\) and \(W\), despite intervening calls.

Neither \(S_2\) nor \(S_3\) is guaranteed zero. Nor are the three direct-base observations guaranteed equal.

### Reduced results and terminal preparation

A later unsigned 32-bit dependency result is shifted right by 18 and written to the reduced-result state. Its range is 0 through 16,383.

Subsequent argument expressions shift this reduced value right by 19, producing zero. They do not extract another field from the original result. A separate later result is reduced the same way for further calls.

Further word stores propagate captured values or zero. The final preparation reads the selector byte at numerical address one and writes the low byte of an initially retained shifted dependency result at selector plus 17.

### Terminal cycle

Each iteration contains ten indirect calls, in two groups of five.

The first group receives the current carried 32-bit value and the previously retained selector shifted left by 18. After those five calls, the function rereads the selector byte at address one and writes a byte at the newly observed selector plus 17.

The written byte is a separate retained value shifted right by 22 and narrowed to eight bits.

The second group begins with the first group’s final result shifted left by two. After its five calls, the next carried value becomes the final result shifted left by two, and the retained byte-value source becomes zero.

Consequently, the first cycle write may be nonzero. Every later cycle write explicitly stores zero. Destinations may continue changing because address one is reread each iteration. No exit condition appears.

## Side effects

Direct effects include byte, halfword, and word writes across computed address families, low numerical addresses, and shared storage. Indirect dependencies may have additional effects that are not established here.

No allocation, release, ownership transfer, or retention contract is visible. Passing an address does not establish borrowing, ownership, release, or preservation.

There is no rollback or transaction boundary. Partial execution can leave all preceding effects observable.

Thread safety, reentrancy, interrupt safety, and synchronization are **documented_only**. No exclusion guarantee appears.

## Dependencies

F-ac2294ceaf45 is the only supplied opaque function ID. No opaque IDs are supplied for its indirect dependencies; their identities remain unresolved.

Established interactions include zero through four explicit arguments, ignored results, 32-bit results, split 64-bit results, and secondary result channels. Results feed addresses, displacements, stores, and later calls.

Dependency signatures, ABI details, memory effects, termination, error behavior, and ownership remain **documented_only**. Similar target-construction arithmetic does not establish identical targets or interchangeable contracts.

## Acceptance examples

These are conditional static expectations, not executed tests.

- **Different shared-base observations:** If the three reads yield 1, 2, and 3, the six clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Substituting one common base changes behavior.
- **Repeated opening writes:** With valid destinations and returning dependencies, all eighteen opening stores occur in table order. Retaining only final memory contents is insufficient.
- **Unsigned selector:** A selector of 255 selects numerical byte destination 272, not a negative address.
- **Captured staged value:** If \(S_1=7\) and a later dependency changes the shared location to 9, the specified later word store uses \(7\) shifted left by five, not \(9\).
- **Distinct late observations:** If \(S_2\) differs from \(S_3\), the direct byte writes use \(S_2\), while the later scaled word destination uses \(S_3\).
- **Retained direct base:** If \(G_2=2\) and \(G_3=3\), the two direct byte destinations are 19 and 20. The later word read is at 192, even if a dependency subsequently changes the direct-base state.
- **Independent address-68 inputs:** If the three fixed-address reads observe 11, 22, and 33, the two call groups receive 11 and 22 respectively, and the later word store receives 33. A subsequent computed read with \(T=1\) reads address 69 independently.
- **Reduced unsigned result:** An all-ones 32-bit result shifted right by 18 becomes 16,383; shifting that reduced value right by 19 yields zero.
- **Terminal continuation:** With successful accesses and returning dependencies, execution continues indefinitely. After the first cycle write, subsequent cycle writes store zero while selectors may redirect them.

## Uncertainties

The following remain **documented_only**:

- Fidelity of the recovered interface, control flow, and removed-region annotations.
- Actual calling convention and implicit input requirements.
- Shared-storage widths where not explicit, overlap, aliasing, and semantic meaning.
- Address validity, alignment, endianness, and hardware access semantics.
- Exact overflow and signed-shift behavior.
- Dependency identities, contracts, ownership, errors, and termination.
- Runtime values and concrete destination sets determined by external observations.
- Fine-grained operand evaluation order where the representation does not establish it.
- Intended structures, synchronization, and resource lifetimes.

Unknown values do not erase established access events, captured-value reuse, or rereads. Replacing low-address accesses with buffer operations, merging shared observations, assuming harmless dependencies, or introducing normal completion would add unsupported behavior.

## Evidence

Established evidence consists solely of the supplied static representation: access widths and expressions, ordered calls and stores, distinct shared and fixed-address observations, explicit retained-value uses, result splitting, and unconditional terminal repetition.

The supplied annotations report removed unreachable regions and overlapping global storage. These limit confidence in reconstruction; they do not independently establish runtime behavior.

**[INFERENCE]** Initialization-like intent follows from clearing and staged programming patterns only.

No runtime tests, smoke runs, executable traces, dependency experiments, or implementation access beyond the embedded material have been performed.
