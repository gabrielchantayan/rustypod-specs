<!-- Trusted provenance: F-ef82e184fec0; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-ef82e184fec0

## Purpose

F-ef82e184fec0 performs an ordered sequence of indirect calls, address-derived memory accesses, shared-state updates, and an unconditional terminal loop.

The supplied static representation does not establish a domain-level purpose. Initialization, reset, device programming, and dispatch are possible interpretations, not behavioral requirements. Labels associated with shared storage do not establish hardware operations.

**If execution reaches the terminal loop and its calls and accesses continue to complete, the routine never returns normally.**

This contract distinguishes explicit static evidence from arithmetic interpretation and unresolved behavior. No runtime tests have been performed.

## Interface

### Explicit inputs

The apparent interface has four positional inputs and no explicit return value.

| Input | Representation | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the represented body. |
| Second | 32-bit opaque value | No explicit use in the represented body. |
| Third | Address represented as a pointer to a signed 16-bit quantity | Used directly as a halfword destination and numerically scaled to derive addresses and call arguments. |
| Fourth | 16-bit opaque value | Supplies data for initial halfword stores. |

The third input is not established to designate a conventional buffer. Address multiplication is numeric address arithmetic, not indexing relative to an allocated object.

The first two inputs are unused in the explicit representation. Whether unresolved dependencies can observe their incoming machine-state representations is **documented_only**.

### Additional entry state

Execution also depends on:

- Incoming control-related state used to derive the first indirect target.
- An incoming 32-bit value shifted left by four for the first call.
- An incoming signed 16-bit value used in initial stores.
- Shared storage supplying addresses, selectors, and state.
- Primary, paired, and secondary call-result channels.

The four explicit inputs therefore do not determine the complete observable trace.

### Outputs, errors, and preconditions

There is no explicit success result, error code, or normal return. Outputs are calls, memory accesses, shared-state updates, and continued loop execution.

For any execution prefix to complete, its call targets must be callable and its memory addresses must permit the represented access widths. This includes numerically derived low addresses and, in one established block, address zero. Alignment, mapping, and calling-convention requirements are environment-specific.

No explicit null, range, alignment, or result checks are visible. Faults, nonreturning dependencies, and nonlocal control transfers have no specified recovery result.

## Behavior

### Arithmetic and access model

The representation distinguishes 8-bit, 16-bit, and 32-bit accesses and results containing two 32-bit components.

Arithmetic consequences below use a **32-bit bit-vector interpretation**: multiplication, addition, and left shifts discard overflow modulo \(2^{32}\). This is an interpretation of the represented machine operations, not a claim that the signed expressions have portable language semantics.

Under this model:

- Byte and halfword stores retain the low 8 and 16 bits respectively.
- Unsigned right shifts insert zeros.
- Splitting a paired result identifies low and high 32-bit components, not an in-memory byte order.
- Numeric address scaling does not imply object membership.
- Equal final memory contents do not make repeated stores interchangeable.

For a base \(B\) formed by shifting a 32-bit result component left by 16:

- \(B\)'s low 16 bits are zero.
- The low 16 bits of \(B\), \(B\) shifted left by eight, and \(B\) shifted left by ten are zero.
- \(256B\) has its low 24 bits zero, but need not be zero.
- Specifically, \(256B=(B\mathbin{\&}\text{0x00ff0000})\times256\) modulo \(2^{32}\).
- The offset \((B\mathbin{\&}\text{0x00ffffff})\) shifted right by 14 is a multiple of four from zero through 1020.

Thus, a zero-valued truncated store can target a nonzero address. Address zero follows only when the relevant surviving address bits are also zero.

### Entry calls and input-derived halfword stores

Four indirect calls occur before the initial explicit stores:

1. A call receiving twice the third input's numeric address and the additional incoming word shifted left by four.
2. A call with no displayed arguments.
3. A call receiving the doubled input address twice.
4. Another call with no displayed arguments.

The first target depends on incoming control state. The other targets are represented through numeric target expressions; no dependency contracts are supplied.

Let \(A\) denote the third input's numeric address, \(V\) the fourth input, and \(H\) the additional incoming signed halfword. The initial store trace contains 18 halfword stores, with no intervening call:

| Ordered group | Stores, in order |
|---|---|
| First pair | \(V\) at \(2A\); low 16 bits of \(H\) shifted left by five at \(A\). |
| Second pair | \(V\) at \(128A\); the same shifted halfword at \(64A\). |
| Next three pairs | Each writes \(V\) at \(128A\), then low 16 bits of \(128A\) at \(64A\). |
| Final four pairs | Each writes zero at \(128A\), then low 16 bits of \(128A\) at \(64A\). |

Aliasing does not remove any store from this trace.

### Shared-address clearing and the first three reset-state assignments

An early shared word supplies numerically scaled destinations. Its represented uses include a capture for subsequent stores and additional uses while forming the first destinations; the evidence does not justify treating shared storage as immutable.

Six halfword zeros are written in order at addresses scaled by 64, 32, \(2^{20}\), \(2^{19}\), \(2^{20}\), and \(2^{19}\). The final four use the captured word.

The reset-associated shared location then receives its **first explicit zero assignment**.

Four calls follow: a four-zero-argument call, a no-displayed-argument call, a two-zero-argument call using a captured zero, and another no-displayed-argument call. The reset-associated location then receives its **second explicit zero assignment**.

A further eight-call chain passes zeros, returned words, and shifted returned words. Its results are not validated. The reset-associated location then receives its **third explicit zero assignment**, before the extensive call-result-derived halfword region.

These assignments are distinct observable events, not one initialization that may be moved across the intervening calls.

### Call-result-derived halfword region

Paired call results supply high 32-bit components used to form bases shifted left by 16. Calls between store groups consume low and high components, scaled values, and previously captured operands.

For the first such store base, the four-store pattern is:

- Zero at twice the base.
- Zero at the base plus its masked, right-shifted offset.
- Low 16 bits of the base shifted left by two at twice the base.
- Low 16 bits of the base shifted left by eight at the base.

All four stored values are zero under the stated arithmetic model, but their destinations are not generally zero.

A second base has the same four-destination shape. Its values are explicit or previously captured narrow zeros.

Four further base groups each contain two initial halfword stores, intervening calls, and two scaled-destination stores:

- The initial destinations are twice the base and the base plus the masked offset.
- A later call supplies an independent word offset.
- The final destinations are \(256B\) plus that returned offset, followed by \(256B\).

In the first of these four groups, the offset-added store receives a narrow field obtained from the base's masked bits: its retained value is either zero or 32768. The following store receives the low halfword of the base shifted left by eight, which is zero. In the remaining three groups, these final store values are zero; one obtains its final narrow zero from a left shift by ten rather than eight.

The destination \(256B\) retains base bits 16–23 in address bits 24–31. Neither that destination nor its offset-added counterpart may be replaced unconditionally with address zero.

The region ends with additional halfword writes:

- A smaller address is derived by masking the final base to 24 bits and shifting right by eight.
- The low halfword of an independently returned word is written at twice that smaller address; zero is written at the smaller address.
- Two pairs write that returned halfword at twice the original base and zero at the original base.
- Four zero stores use the original base shifted right by 16, scaled alternately by \(2^{23}\) and \(2^{22}\).

The reset-associated location then receives its **fourth explicit zero assignment**.

### Captured-zero and secondary-result stores

A subsequent call sequence uses explicitly captured zeros and shifts of those zeros. Its following uninterrupted store block contains **12 halfword zero stores to numeric address zero** under the stated arithmetic model.

The reset-associated location then receives its **fifth explicit zero assignment**. No further direct assignment to that location is shown.

A paired-result call chain supplies a base for two halfword zero stores, first at twice the base and then at the base.

Four later call sequences supply bases through a secondary result channel. Their store counts are respectively four, four, four, and two, alternating between twice the supplied base and the base. Every store writes a halfword zero. The secondary channel is not established to return owned or allocated memory.

### Selected-byte transfers and word-state operations

The later body repeatedly reads an unsigned selector byte and writes a byte to the numeric address equal to the selector value plus 17. For these byte-selected destinations, the address range is 17–272 inclusive.

This is not an offset from the selector's storage address.

Written data includes zero, truncated scaled results, low bytes of word reads, and extracted upper fields. A recurring transfer reads a word at a derived address plus four and writes its low byte to a selected destination. Some address sequences advance by eight; others change source through calls, paired results, secondary results, or selector-derived arithmetic. A uniform array traversal is not established.

Interspersed word stores frequently use a scaled address plus 20. Scaling factors and address sources vary. The common offset does not establish a single structure layout.

Other explicit effects include:

- Paired byte writes at a computed base plus 17 and then plus one.
- A byte write at a scaled address plus 28.
- A byte transition to eight and later five at a captured base plus 17.
- Word reads through call-derived addresses, including reads at offsets zero and four.
- Passing addresses 12 bytes beyond particular word-read bases to dependencies.

Memory values captured before calls remain the represented operands where reused. Conversely, later explicit reads are fresh observations, even when their address expression repeats.

### Auxiliary shared-state chronology

The auxiliary shared location has a specific visible chronology:

| Event | Ordering and use |
|---|---|
| First zero assignment | Immediately after the last secondary-result halfword pair, before the long selected-byte and word-state sequence. Its assigned expression evaluates to zero. |
| First later read | After many calls and transfers, immediately after a word store of an extracted field shifted left by five. The auxiliary value is captured before another call chain. |
| Use of first capture | After intervening calls, the captured value shifted left by five is written to a call-derived word destination plus 20. This is not a reread. |
| Second zero assignment | Much later, after another low-byte/upper-field transfer sequence and its following calls. |
| Second later read | After five calls and a word zero store at a call-derived scaled address plus 20. |
| Uses of second capture | After further calls, its low byte is written using a fresh reset-associated selector read. Later, its bits 22–29 supply another byte write. |
| Third later read | After further calls, a selector-derived word read, and a word store of that read value. The auxiliary value is multiplied by \(2^{25}\) and captured as an address component. |
| Use of third capture | After another five-call chain, the previously read word is stored at the captured address component plus 20. |

None of the three later reads can be replaced with the earlier assigned zero. Dependencies may change shared storage, and computed accesses may alias it. Equally, later dependency mutation does not retroactively change an already captured operand.

### Reset-associated selector chronology

A separate reset-associated selector global is read afresh at three later sites:

1. During the long selected-byte sequence, its value is captured and a byte zero is written at that value plus 17. The capture also supplies subsequent arguments and address arithmetic.
2. After the auxiliary location's second later read and another call chain, the selector global is read again. Its value plus 17 receives the auxiliary capture's low byte.
3. After further calls, the selector global is read a third time. Its value plus 17 receives the low byte of the auxiliary capture shifted right by 22.

The third selector capture is retained across another call chain and then multiplied by 64 to obtain a word-read address. That word supplies later word stores.

These three reads are distinct from each other and from the five reset-associated zero assignments. The selector global's exact declared width and overlap relationships are not supplied; the 17–272 range established for unsigned-byte selectors must not automatically be applied to it.

### Fixed-address reads and supervisor-associated state

The fixed numeric address 68 is read separately at three sites:

- After the byte transition to eight, to supply an argument.
- After intervening calls and the transition to five, to supply another argument.
- Much later, after the auxiliary-state sequence, to supply a word store at a call-result-derived address scaled by eight, plus 20.

A later word read uses address 68 plus an extracted field. It is another access, not reuse of the third fixed-address value. Intervening calls prevent any assumption that these observations are equal.

Later, a returned unsigned word shifted right by 18 is assigned to a supervisor-associated shared location. The captured value is between zero and 16383. Its subsequent right shift by 19 is therefore zero. This arithmetic does not establish a supervisor operation or guarantee that the shared location itself remains unchanged.

### Terminal loop

Before the loop, a returned word shifted left by two is captured. A fresh unsigned byte read from numeric address one selects a destination plus 17 for its low byte.

Each iteration contains ten indirect calls in two groups of five, with one selected-byte write between them:

- The first group receives the current shifted-result operand and the previously sampled selector shifted left by 18.
- After that group, address one is read afresh.
- The selected destination receives the low byte of a separate captured operand shifted right by 22.
- The second group uses the first group's final result shifted left by two.
- Its final result, shifted left by two, becomes the next iteration's current operand.
- The separate operand supplying the intervening byte write is explicitly replaced with zero.

Consequently, the first iteration's intervening byte write may be nonzero; every later corresponding write is zero. Destinations can still change with fresh selector reads. The continuing result-derived call operand is not generally zero.

There is no visible exit condition, break, return, or normal error path.

## Side effects

The routine performs direct byte, halfword, and word accesses; five explicit reset-associated zero assignments; two auxiliary zero assignments and three later auxiliary reads; three later reset-associated selector reads; and a supervisor-associated assignment.

Different shared labels must not be assumed independent: the supplied representation reports overlapping global symbols.

No direct allocation or release is established. Inputs and call-produced addresses have no demonstrated ownership transfer. Dependencies are not assumed to allocate, retain, release, preserve, or extend the lifetime of memory.

Displayed sequencing between separate calls and accesses is significant. Operand evaluation order within a single expression is not fully established. No rollback, transactionality, synchronization, or reentrancy guarantee is visible.

## Dependencies

**F-ef82e184fec0** is the only supplied resolved opaque function ID. No opaque IDs or contracts are available for its indirect dependencies; their identities remain **documented_only**.

Visible dependency properties include zero through four displayed arguments, ignored results, word results, paired word results, and secondary result channels. Repeated target-expression shapes do not establish identical dependencies or purity.

Unknown dependency effects do not erase the established chronology of direct accesses. They prevent assuming unchanged memory between those accesses.

## Acceptance examples

These examples are conditional consequences of static evidence, not executed tests.

1. **Initial trace:** If the first four calls return and destinations are writable, all 18 initial halfword stores occur in order. Coalescing repeated pairs violates the trace.

2. **Input aliasing:** If the third input is numeric zero and accesses complete, all initial stores target zero; the last writes zero. Earlier writes remain observable events.

3. **Scaled address versus stored data:** For a shifted base of 65536, \(256B\) is 16777216, not zero. A store there can nevertheless write zero because its data is truncated from the base shifted left by eight.

4. **Conditional address collapse:** For a shifted base of 16777216, \(256B\) is zero modulo \(2^{32}\). Collapse depends on the surviving address bits.

5. **Selector interpretation:** An unsigned selector byte of 200 selects numeric destination 217, not the selector's storage address plus 17.

6. **Auxiliary mutation:** If a dependency changes the auxiliary location to three before its second later read, that capture supplies low byte three and upper-field byte zero. The earlier explicit zero assignment cannot replace the read.

7. **Captured auxiliary address:** If the third auxiliary read yields one, its captured scaled component is 33554432. A later mutation does not change the represented destination 33554452 for the subsequent word store.

8. **Fresh selector-global reads:** If the three reset-associated selector reads yield three, nine, and four, their associated byte destinations are 20, 26, and 21. The final capture later supplies word-read address 256.

9. **Separate fixed reads:** If address 68 changes across intervening calls, the three fixed-address reads may supply different values. A single cached observation is insufficient.

10. **Zero block and loop:** The captured-zero block produces 12 uninterrupted halfword zero stores at zero. If execution later reaches the loop and continues, only its first intervening byte write may use a nonzero seed; normal return never occurs.

## Uncertainties

The following remain **documented_only**:

- Domain purpose and reliable callable-body boundaries.
- Complete calling convention and additional entry-state requirements.
- Dependency identities, effects, result meanings, and ownership.
- Actual target semantics for problematic signed arithmetic.
- Byte order, alignment, and address-space mappings.
- Exact declarations, access extents, and overlap of incompletely typed globals.
- Whether low addresses represent memory, devices, or invalid accesses.
- Hardware significance of repeated writes.
- Fault handling and nonlocal control transfers outside the represented body.
- Behavior absent from the supplied representation.

These uncertainties do not justify eliminating repeated accesses, replacing fresh reads with earlier zeros, or interpreting zero store data as a zero destination.

## Evidence

This contract uses only the supplied static representation. Explicit access widths, call boundaries, captures, rereads, five reset-associated assignments, auxiliary-state chronology, address transformations, and unconditional looping provide the established evidence. Arithmetic simplifications are conditional on the stated 32-bit model.

Notices concerning omitted unreachable regions, overlapping globals, and altered analysis processing limit completeness; they do not establish additional behavior.

No implementation access, dependency inspection, runtime execution, tracing, or tests were performed.
