<!-- Trusted provenance: F-fa881a2bbf87; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fa881a2bbf87

## Purpose

F-fa881a2bbf87 performs an ordered sequence of indirect invocations and memory updates, then enters an unconditional repeating sequence. No normal return path is represented.

Its established effect is mutation of address-derived state: 16-bit initialization and clearing, byte writes selected by byte reads, 32-bit state updates, and publication of a shifted dependency result.

**Inferred intent:** The sequence resembles initialization followed by continuing state or device servicing. No device identity, application purpose, reset operation, or processor exception is established.

This contract distinguishes represented static behavior from arithmetic consequences that require a machine-width interpretation. Unavailable execution semantics and dependency contracts are marked **documented_only**. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Visible use |
|---|---|---|
| First | 32-bit opaque value | No explicit use. |
| Second | 32-bit opaque value | No explicit use. |
| Third | Pointer to a signed 16-bit element | Numeric address operand and destination of a 16-bit store. |
| Fourth | 16-bit opaque pattern | Repeatedly stored through input-derived addresses. |

The absence of explicit uses for the first two inputs does not establish a complete calling convention or prove their irrelevance to underlying execution.

Let \(P\) denote the numeric third-input address and \(V\) the fourth-input pattern. Products such as \(64P\) are numeric addresses, not element indexes. No buffer length or allocation covering these destinations is supplied.

Additional entry dependencies include a 32-bit quantity shifted left four, a signed 16-bit quantity shifted left five, and a control-address quantity selecting the first indirect target. The explicit signature is therefore insufficient to describe standalone invocation requirements.

### Memory-state terminology

The following are descriptive storage roles, not dependency identities:

- **Clearing-source global:** read separately to derive early clearing destinations.
- **Repeatedly cleared global:** explicitly cleared at several earlier boundaries.
- **State global:** assigned zero before the byte/word region and again later; separately observed between calls.
- **Address-selector global:** read numerically for byte destinations and, through a retained observation, a later word-read address.
- **Publication global:** receives an unsigned shifted dependency result.

These roles do not establish disjoint storage. Reported overlapping symbols prevent assuming independent objects.

### Widths, outputs, and preconditions

The representation predominantly uses 32-bit address arithmetic, unsigned byte reads, byte stores, 16-bit stores, and 32-bit reads and stores. Some results use 64-bit carriers whose lower and upper 32-bit portions are consumed separately.

Stores retain only their destination width. Logical shifts of explicitly unsigned 32-bit values have the represented unsigned interpretation. Signed shifts, overflow, pointer conversions, alignment, byte order, and some global widths remain **documented_only**.

Arithmetic examples below assume 32-bit machine-width address calculations. They are not portable signed-arithmetic guarantees.

There is no explicit return value or error status. Reaching any later operation requires all preceding accesses and dependencies to complete. Validity must cover every reached destination and access width, including address zero and low numeric byte-write destinations.

## Behavior

### Entry and input-derived initialization

Four indirect invocations precede the first explicit store. Their represented arguments, in order, are:

- Twice \(P\), together with the additional entry quantity shifted left four.
- No represented arguments.
- Twice \(P\) in both represented argument positions.
- No represented arguments.

These arguments do not require reading the element at \(P\).

The subsequent 16-bit write trace begins with \(V\) at \(2P\), followed by the low halfword of the signed entry quantity shifted left five at \(P\). It then writes \(V\) at \(128P\) and the shifted entry quantity at \(64P\).

Three further ordered pairs write \(V\) at \(128P\), then the low halfword of \(128P\) at \(64P\). Four final pairs write zero at \(128P\), then that same address-derived halfword at \(64P\).

Consequently, this region contains eight stores at \(128P\): four containing \(V\), followed by four containing zero. It also contains eight stores at \(64P\), interleaved as described. Equivalent final contents do not replace the ordered writes, particularly when destinations alias or map to externally significant storage.

### Separate observations for early clearing

The clearing-source global is evaluated three times before the first clearing store:

1. An observation is retained for the later large-scale destinations.
2. A separate observation determines the destination multiplied by 32.
3. A further observation determines the first clearing destination, multiplied by 64.

The six 16-bit zero stores then address, in order:

| Position | Destination basis |
|---|---|
| First | Third observation multiplied by 64 |
| Second | Second observation multiplied by 32 |
| Third and fifth | Retained first observation multiplied by \(2^{20}\) |
| Fourth and sixth | Retained first observation multiplied by \(2^{19}\) |

There is no represented intervening call among these three observations. Nevertheless, the representation does not express a single captured snapshot. Consolidation requires an additional assumption that ordinary-memory reads remain stable and have no independent observation effects.

The repeatedly cleared global is then assigned zero. Further indirect chains pass explicit zeros, prior results, and shifted results, with additional clearings between chains. No success, null, range, or alignment checks are represented.

### Result-derived halfword updates

A substantial middle region derives numeric bases from upper 32-bit portions of split results, often shifted left 16. For a base \(B\), recurring 16-bit destinations include:

- \(2B\).
- \(B+((B\mathbin{\&}\text{0x00ffffff})\gg14)\).
- \(B\).
- \(256B\).
- \(256B\) plus an ordinary dependency result.

These are address relationships, not established fields of allocated objects.

The initial such group writes zero at \(2B\), zero at the masked-displacement destination, an address-derived halfword again at \(2B\), and a shifted address-derived halfword at \(B\). Later groups retain halfwords across intervening calls and use them at the displaced destination. Some repeat the doubled-address write before the base write; others obtain a displacement result before writing the displaced scaled address and then the undisplaced scaled address.

Under the represented 32-bit interpretation, a base formed by shifting left 16 has a zero low halfword. Additional left shifts preserve that zero low halfword. Several nonliteral store expressions therefore truncate to zero. This does not eliminate their memory accesses or intervening calls.

A later base is derived by retaining 24 address bits and shifting right eight. Further writes target this reduced base, its double, the preceding base, and that preceding base’s double. Paired zero stores then target large scales of an unsigned right-shifted address value.

No result-derived address is visibly validated.

### Explicit zero-address region

A later region explicitly establishes zero working values before deriving destinations through shifts and multiplication. It contains twelve represented 16-bit zero stores whose destinations all evaluate to numeric address zero.

These are not an empty-buffer operation. Writable or device-mapped address zero may make the repeated stores observable. An inaccessible address zero may prevent all later behavior.

### Ordinary and secondary result destinations

Further chains obtain destinations both as ordinary results and through represented secondary result channels. A first ordinary destination receives zero at its double and then at itself. Three subsequent secondary destinations each receive two ordered doubled/direct zero pairs. A fourth receives one such pair.

The state global is then assigned zero. The secondary channels’ authoritative calling-convention meaning remains unknown, but their visible use as destination inputs is established.

### Byte selection and word-state updates

The following region interleaves indirect chains with unsigned byte reads, selected byte writes, word reads, and word stores.

For an explicitly unsigned byte selector \(s\), the selected destination is the numeric address \(s+17\), between 17 and 272 inclusive. It is not demonstrated to be an offset within another object.

Recurring transfers read a 32-bit word at a computed base plus four and write its low byte to a destination selected through another computed byte-read address. Other transfers use upper bits of retained words. Clearing writes use freshly read selectors after intervening calls. Selectors may themselves feed subsequent selector-read addresses, including doubled or quadrupled values plus one.

A word read and selector read both precede their dependent byte write. Where they appear together within a single represented assignment, their mutual evaluation order is not independently established. Explicitly separated captures retain their stated order.

Word stores include destinations of the forms \(4R+20\), \(16R+20\), and other scaled values plus 20. Values include zero, retained selectors, scaled results, and shifted earlier observations. The repeated displacement does not establish a uniform object layout.

### State-global and address-selector observations

The following global-read dependencies are explicit behavior, not merely possible dependency side effects.

**Earlier address-selector observation.** Within the byte-transfer region, the address-selector global is read numerically. Zero is written at that observation plus 17. The captured value survives subsequent calls, supplies later call arguments, and is subsequently used to read an unsigned byte at twice the captured value plus one. The newly read byte then selects another zero-write destination.

**Earlier state-global observation.** Later, after a word store based on a split result, the state global is read and retained. Multiple indirect invocations follow. A subsequent 32-bit store at four times a later result plus 20 receives the retained state observation shifted left five. This store does not reread the state global. Its earlier zero assignment does not establish that this observation is zero.

**Later clearing and observation.** After additional byte and word operations, the state global is assigned zero again. A five-invocation chain follows, then a zero word store at four times its final result plus 20. Only after that store is the state global read again and retained.

A further five-invocation chain precedes a fresh address-selector-global read. A byte store at that newly observed address plus 17 receives the low byte of the retained state value. Later calls receive shifted forms of that same retained state observation.

After those calls, the address-selector global is read separately again. This second later observation is captured. A byte store at the captured address plus 17 receives the low byte of the retained state value shifted right 22.

More calls follow. A 32-bit word is then read at **64 times the captured address-selector observation**, not at 64 times a newly read global. The word is stored at four times its own numeric value plus 20.

Next, a **fresh state-global read** is multiplied by \(2^{25}\) to derive another destination. That destination is retained across a further call chain, after which the previously captured word is stored at the derived destination plus 20.

Thus:

- The state retained for byte transfers differs from the later state observation used for address derivation.
- The two later address-selector evaluations are separate observations.
- The second later address-selector observation remains the basis of the word-read address across calls.

None may be replaced by an assumed preserved zero or shared snapshot.

### Other later accesses

Additional established relationships include:

- Paired byte stores at offsets 17 and 1 from the same computed base.
- A byte store of 8 at offset 17, followed after calls by a byte store of 5 at the same retained base and offset.
- Separate word reads from fixed address 68.
- A word read at 68 plus a derived value.
- Word reads at offsets zero and four from derived bases.
- Passing a derived base plus 12 to dependencies.
- Passing literal numeric argument \(\text{0x06000000}\) in one invocation.
- A byte store at offset 28 from a quadrupled result, followed by selector-based clearing.

These observations establish individual widths and offsets, not complete records, array extents, or ownership conventions.

### Publication and terminal preparation

An unsigned 32-bit dependency result is shifted right 18. The result is stored to the publication global before an invocation receives it in three represented argument positions. Its range is 0 through 16,383.

A later result is independently shifted right 18. Subsequent right shifts by 19 of these already-reduced unsigned values yield zero.

Additional selector-based clearings and word stores precede terminal entry. No storage label establishes that publication causes an exception or supervisor transition.

### Terminal repetition and retained selector

Immediately before the loop, a dependency result is shifted left two to form the current 32-bit value. An unsigned byte is read from address 1 and retained as the selector. The low byte of the current value is written at the selector plus 17. The current value is also retained separately for the first iteration’s later byte write.

Each iteration has two groups of five indirect invocations.

The first invocation receives:

- The current shifted result.
- The **already-retained selector shifted left 18**.

For the first iteration, that selector is the pre-loop observation. For subsequent iterations, it is the preceding iteration’s intervening observation. No selector read occurs at iteration entry.

After the first five invocations, address 1 is read afresh. This observation becomes both the intervening byte-write selector and the selector retained for the next iteration. The intervening write stores the low byte of the separately retained value shifted right 22.

The second group’s first invocation receives the first group’s final result shifted left two. Its final result, also shifted left two, becomes the next iteration’s current value.

At the iteration boundary, the separate value supplying the intervening byte write is set to zero. The first iteration therefore writes bits 22–29 of the pre-loop shifted value; later corresponding writes contain zero. Selector capture timing remains significant even if calls change address 1 after its observation.

There is no represented exit, timeout, status check, or normal return.

## Side effects

Direct effects comprise ordered byte, halfword, and word accesses; repeated global clearings; result publication; and unbounded indirect invocations if terminal execution continues.

No bounds checks, rollback, atomic multi-access transaction, or explicit error recovery are represented. Faults or nonreturning dependencies may leave partial updates.

No operation is identified as allocation or release. Dependencies must not therefore be assumed either to own memory or to avoid allocation and release. No ownership transfer is established for inputs, derived addresses, or addresses passed onward.

Reentrancy, synchronization, thread safety, and preservation of unrelated or overlapping storage are **documented_only**.

## Dependencies

The supplied mapping identifies only F-fa881a2bbf87. It does not resolve any indirect invocation to an external opaque function ID or establish a self-call. External identities are **documented_only**; recurring invocation shapes do not justify inventing dependency identities.

Visible boundaries establish zero through four represented arguments, including numeric addresses, zeros, shifted quantities, captured words, and earlier results. Results appear as ordinary 32-bit values, split 64-bit carriers, and secondary outputs.

Dependencies may alter globals, selectors, or pointed-to storage. Their blocking, failure, ownership, allocation, release, and nonlocal-control effects remain unknown.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Initial trace:** With \(V=\text{0x1234}\) and valid distinct destinations, \(128P\) receives four writes of \(\text{0x1234}\), then four zero writes, interleaved with the specified \(64P\) writes. Matching final contents alone is insufficient.

- **Separate clearing observations:** If the retained, times-32, and times-64 observations are respectively 1, 2, and 3, the six zero-store destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. Consolidating them to one observation would be incorrect under these conditions.

- **Retained state:** If the earlier state observation is 7 and calls later change the global to 9, its specified shifted word store receives 224, not 288.

- **Later global timing:** If the later retained state is \(\text{0x00400003}\), the two associated byte values are 3 and 1. If their separate address-selector observations are 3 and 9, the destinations are 20 and 26. The later word read uses address 576 from captured selector 9, even if the global subsequently changes.

- **Fresh state-derived address:** If the subsequent fresh state observation is 3, its retained destination plus 20 is \(\text{0x06000014}\). It is not derived from the earlier retained state.

- **Zero-address access:** Reaching the explicit-zero region with writable address zero requires twelve halfword zero stores. Continued execution after an access fault is not established.

- **Unsigned publication:** A result of \(\text{0xffffffff}\) publishes 16,383, not a negative value.

- **Loop-carried selector:** A pre-loop selector of 3 supplies \(\text{0x000c0000}\) as the first iteration’s second argument. An intervening selector of 9 supplies \(\text{0x00240000}\) on the next iteration, regardless of later unobserved changes to address 1.

- **First-iteration distinction:** A pre-loop shifted value of \(\text{0x00400000}\) produces intervening byte value 1 in the first iteration and zero thereafter.

- **No completion:** If calls and accesses complete indefinitely, execution continues looping rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Complete calling convention and additional entry-state requirements.
- Indirect dependency identities and contracts.
- Valid mappings, alignment, byte order, and access permissions.
- Some global widths, overlap relationships, and observation semantics.
- Authoritative signed arithmetic and pointer-conversion behavior.
- Fidelity of split and secondary result relationships.
- Application meaning of repeated writes and numeric displacements.
- Behavior after faults, dependency failure, or external control transfer.

The supplied representation reports omitted unreachable material. This contract does not establish the semantics of that omitted material or exhaustive underlying execution.

## Evidence

Evidence is exclusively static: represented accesses, explicit captures, arithmetic widths, invocation boundaries, and unconditional terminal control flow.

In particular, the representation distinguishes three early clearing-source evaluations, retained and fresh state-global observations, separate address-selector-global evaluations, and a loop-carried selector captured before its later use. Those dependencies are established; preservation of their backing storage is not.

Initialization or device-servicing purpose is inference only. No implementation inspection beyond the supplied representation, dependency inspection, runtime observation, or runtime testing supports stronger claims.
