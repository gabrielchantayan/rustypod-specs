<!-- Trusted provenance: F-cca4beb9708a; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-cca4beb9708a

## Purpose

F-cca4beb9708a performs an ordered prefix of indirect calls and memory updates, then enters an unconditional repeating call-and-write phase.

The supplied static representation does not establish an application-level purpose. Initialization, reset, device configuration, and interpreted execution remain possible interpretations, not contractual meanings. Labels associated with shared storage do not establish that clearing that storage resets a subsystem.

The supported characterization is:

- Behavior depends on explicit arguments, implicit entry state, dependency results, and memory.
- Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words.
- Address calculations frequently scale numeric addresses rather than advance within an allocation.
- The representation contains repeated accesses whose displayed sequence is significant static evidence. Whether each access is separately externally observable depends on actual execution and memory semantics.
- If execution reaches the final loop and all subsequent calls and accesses complete normally, no normal return occurs.

## Interface

### Explicit inputs

| Position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the displayed body. |
| Second | 32-bit opaque value | No explicit use in the displayed body. |
| Third | Pointer to 16-bit storage, also treated as a 32-bit numeric address | Supplies address-derived arguments, destinations, and truncated values. |
| Fourth | 16-bit opaque value | Supplies repeated halfword-store payloads. |

The third argument is not established to identify a conventional buffer. No length, capacity, element count, or terminator is supplied. Accesses are not confined to a contiguous region beginning there.

The first two arguments’ lack of explicit use does not resolve their significance under the actual calling convention or dependencies’ implicit inputs.

### Implicit inputs

Additional inputs include an incoming control-location value, an incoming byte used in early stores, an incoming integer used in an early call argument, incompletely described additional result-register values, and shared memory.

The explicit argument tuple alone therefore does not determine execution.

### Outputs and completion

No explicit return value or recoverable error result is represented. Outputs comprise direct memory updates and dependency effects.

The final loop has no visible exit. Earlier or later faults, traps, dependency non-return, or nonlocal transfers may prevent further progress; their handling is unknown.

### Preconditions

Uninterrupted execution requires every reached indirect target to be executable and every reached memory access to be valid for its width and operation. This includes low numeric addresses and scaled destinations potentially unrelated to the third argument’s allocation.

No null, alignment, bounds, or validity checks are visible. The representation supplies no ownership or lifetime guarantee for any accessed address.

## Behavior

### Widths and arithmetic

Let \(P\) denote the third argument’s numeric address and \(H\) the fourth argument’s 16-bit pattern. These are specification notation, not implementation identifiers. Offsets below are in bytes.

The representation uses 32-bit integers and addresses, 8-bit and 16-bit truncations, and some 64-bit dependency results split into low and high 32-bit halves.

Unsigned calculations admit 32-bit bit-vector interpretation. Several address calculations instead involve represented signed shifts or multiplication. Their overflow and negative-operand semantics are **documented_only**. Equations involving them describe displayed relationships, not portable signed-arithmetic guarantees.

Multiplying \(P\) by 64 denotes a scaled numeric destination, not an offset of 64 bytes from \(P\). Byte order and alignment requirements are not established.

### Indirect-call prefix

The first indirect target is derived from incoming control state plus a fixed displacement. Later targets are derived from fixed internal control locations and displacements. Their identities and semantics are unresolved.

The prefix includes groups of calls without displayed arguments and recurring producer/consumer relationships in which a represented 32-bit result is shifted left by two and passed onward.

Three early byte stores use the implicit incoming byte:

- One destination is a dependency result shifted left by 23.
- Two later destinations are respective dependency results shifted left by three.
- Each of the latter stores precedes a call receiving two equal arguments formed from that result shifted left by 14.

An early call receives two explicit zero arguments. Calls without displayed arguments are not thereby established to lack implicit inputs or side effects.

Immediately before the argument-derived stores, two call pairs use address-derived arguments, including twice \(P\), and an implicit incoming integer shifted left by four.

### Argument-derived halfword stores

Define:

\[
A=\operatorname{low}_{16}(P\times2^{15}),\qquad
B=\operatorname{low}_{16}(P\times2^7).
\]

The uninterrupted store run has the following displayed order:

1. \(H\) at \(2P\), followed by \(A\) at \(P\).
2. \(H\) at \(128P\), followed by \(A\) at \(64P\).
3. Three pairs of \(H\) at \(128P\), followed by \(B\) at \(64P\).
4. Four pairs of zero at \(128P\), followed by \(B\) at \(64P\).

Every store is 16 bits. There are no displayed calls within this run.

Under the stated bit-pattern interpretation, \(A\) is zero for even \(P\) and 0x8000 for odd \(P\). Neither \(A\) nor \(B\) is read from pointed-to payload storage.

Destinations may coincide or partially overlap. Ordered stores cannot be treated as updates to independent objects without additional address evidence. Separate external observation of every repeated store is conditional, not guaranteed by this representation.

### Three shared-integer reads and six clears

The next phase reads the same labeled 32-bit shared integer three times before its first halfword clear:

| Read order | Captured role |
|---|---|
| First | Supplies the final four destinations. |
| Second | Supplies the 32-times destination. |
| Third | Supplies the first, 64-times destination. |

If those reads yield \(S_a\), \(S_b\), and \(S_c\), respectively, the displayed 16-bit zero-store destinations are:

\[
64S_c,\quad32S_b,\quad2^{20}S_a,\quad2^{19}S_a,\quad
2^{20}S_a,\quad2^{19}S_a.
\]

This is not a single-snapshot operation. No displayed call or direct write separates the three reads, but their values are not proven equal under every possible memory and execution model.

All three values are captured before the first store. Consequently, aliasing between a clear destination and the shared integer does not introduce a later reread within these six stores.

### Reset-labeled shared clears

Five assignments of zero to a reset-labeled shared location appear in the represented execution path:

1. After the six shared-integer-derived halfword clears.
2. After a four-zero-argument call pair and a subsequent two-zero-argument call pair.
3. After another call sequence using zero and dependency-derived arguments, before the extensive 64-bit-result phase.
4. After the final result-derived halfword group, before a call-heavy zero-derived phase.
5. After that phase’s twelve displayed halfword zero stores to numeric address zero, before pointer-result clearing.

These are distinct assignments separated by calls or other operations. The access width of this labeled location is not independently supplied. No clear guarantees that later reads, dependencies, or overlapping storage continue to contain zero.

### Result-derived halfword phases

The middle portion combines calls returning represented 64-bit values with halfword stores. Both 32-bit halves may be passed to another dependency together with a third derived argument. High halves also supply addresses through left shifts by 16.

Recurring destination forms include:

- Twice a derived numeric address.
- The derived address itself.
- That address plus its low 24 bits shifted right by 14.
- A fresh dependency result added to another address scaled by 256.

Payloads include zero and truncated address-derived values. These are not conventional copies of halfword input data.

For a 32-bit value \(Q=X\times2^{16}\), its low halfword is zero under bit-vector arithmetic. The low halfword of \(Q\times2^8\) is also zero. Large shifts therefore do not imply preserved nonzero payloads.

A later zero-derived run contains twelve displayed 16-bit zero stores whose numeric destination is zero. Whether reaching these accesses causes a fault, accesses special storage, or succeeds otherwise is environment-dependent.

Subsequent clearing uses one ordinary pointer result and four separately obtained additional result-register address expressions. The ordinary result receives zero stores at twice its numeric address and at the address itself. The first three additional expressions each receive two such pairs; the fourth receives one pair.

These expressions have unknown aliasing. They may coincide, partially overlap, or overlap labeled shared storage. Separate acquisition does not establish separate objects.

### Byte selectors and word fields

A long later phase alternates dependency calls with byte-selected updates and word accesses.

For explicit byte selectors, an unsigned 8-bit read supplies a numeric destination component. Adding 0x11 produces a byte destination between 0x11 and 0x110 inclusive. This range applies to those byte reads, not automatically to every labeled-global selector.

Selector-source expressions include scaled addresses plus one, twice or four times a previously captured selector plus one, and addresses derived from dependency-result halves. Some sources are reread after intervening calls. Retaining an address expression across calls does not retain the byte stored there.

Payloads include:

- Low bytes of shifted dependency results.
- Low bytes of 32-bit memory values.
- Low bytes after unsigned right shift by 22.
- Zero.

The low byte of a word and its low byte after right shift by 22 select different bits.

Word accesses frequently use scaled bases plus 0x14. Visible scales include 4, 8, 16, 512, and larger powers of two. Other access patterns include word reads at offsets zero and four, address formation at offset 0x0C, and byte writes at offsets one, 0x11, and 0x1C. These facts do not establish a complete record layout.

Some paired byte writes use a captured base directly rather than a byte-selected destination. In one such sequence, the byte at base plus 0x11 is assigned 8 and later 5, with dependency calls between assignments.

### Auxiliary shared-word lifecycle

A second labeled shared word has a distinct lifecycle:

- **Initial write:** after additional-result-register halfword clearing, it is assigned an expression derived from an explicitly zero value. The displayed payload is zero.
- **Intervening read:** much later, after word-field and paired-byte updates, the word is captured before further dependency calls. After those calls, the captured value shifted left by five is stored to a result-derived word field. This uses the captured value, not a fresh read at the store.
- **Later clear:** after additional calls and byte-selected updates, the shared word is explicitly assigned zero again.
- **First subsequent read:** after a call group and a result-derived word-field zero store, the shared word is freshly read. That captured value survives further calls and supplies a low-byte payload, shifted call arguments, and a later payload obtained by unsigned right shift by 22.
- **Second subsequent read:** after another intervening call group, the shared word is read again and multiplied by \(2^{25}\). The resulting destination base is captured before more calls; a later word store uses that captured base plus 0x14.

Neither subsequent read may be replaced with the value of the preceding clear without assumptions about dependency effects and aliasing.

### Selector-labeled shared reads

The selector-labeled shared location is read at three distinct points:

1. During the long byte-update phase, a fresh read supplies a destination component for a zero-byte store at that value plus 0x11. Its captured value is subsequently used in calls and further selector-address calculations.
2. After the auxiliary shared word’s later clear and first subsequent read, a fresh selector-global read supplies the destination for the low byte of that captured auxiliary word.
3. After further dependencies, another fresh selector-global read supplies the destination for the auxiliary word’s right-shifted byte payload.

The third captured selector is retained across further calls and then multiplied by 64 to locate a 32-bit read. That retained selector is not a fresh global read.

The selector global’s declaration width is not supplied. The 8-bit bounds established for explicit byte selectors cannot safely be imposed on it.

### Numeric address 0x44 and reduced-result storage

There are three distinct explicit 32-bit reads of numeric address 0x44:

1. After the direct byte assignment of 8 at a retained base plus 0x11, a read supplies an argument to a dependency.
2. After intervening calls and the direct byte assignment of 5 at that same base plus 0x11, a fresh read supplies another dependency argument.
3. Much later, after auxiliary-word and selector-global activity, a fresh read supplies a word-store payload at a dependency-derived destination scaled by eight, plus 0x14.

No value from an earlier read substitutes for a later one. A subsequent word read uses a reduced value plus 0x44; that is a separate computed-address access and is not necessarily at numeric address 0x44.

Near the end, a fresh unsigned 32-bit dependency result is shifted right by 18 and written to another labeled shared word before a call receiving that reduced value three times. The local reduced value remains an input to later calculations; dependencies are not assumed to preserve the shared copy.

A later independent dependency result is also shifted right by 18, without a corresponding displayed write to that shared word. In both cases, shifting the already reduced local value right by 19 yields zero under unsigned 32-bit interpretation.

### Final repeating phase

Before the loop, a dependency result shifted left by two forms a 32-bit value \(V\). An unsigned byte is read from numeric address one, and the low byte of \(V\) is stored at the selector plus 0x11.

The loop then repeats without a termination predicate. Each pass includes:

- A call using a loop-carried shifted result and the previously captured selector shifted left by 18.
- Further calls.
- A fresh unsigned byte read from numeric address one.
- A byte store at that fresh selector plus 0x11.
- Additional calls refreshing the loop-carried shifted result.

The first loop payload is \(\operatorname{low}_8(V\mathbin{\gg}22)\). Its source is then explicitly set to zero, so every later pass writes zero at this point. The refreshed call argument and newly read selector can still change between passes.

## Side effects

Direct writes, reads, and calls occur in the displayed phase order. No transaction, rollback, restoration, or cleanup path is represented. Earlier effects may remain if execution stops.

The static access sequence must not be confused with a guaranteed external trace. Volatility, memory-mapped behavior, atomicity, barriers, and concurrency semantics are not established. Where actual semantics make individual accesses externally observable, repeated stores and fresh reads must be preserved accordingly.

No explicit allocation, release, or ownership transfer is identifiable. Dependencies may nevertheless allocate, retain, transfer, or release resources. No pointer’s continued validity or ownership can be inferred merely from its origin.

All computed destinations may alias other computed destinations or shared storage.

## Dependencies

The supplied opaque mapping identifies F-cca4beb9708a only. No opaque dependency IDs are available for the indirect callees; their identities are **documented_only**. No additional identities, recursive relationship, or equivalence between similar call sites is asserted.

The visible dependency surface includes calls with zero through four displayed arguments, represented 32-bit and 64-bit results, and incompletely described additional result-register outputs.

Unknown properties include complete calling conventions, implicit inputs, normal-return behavior, memory effects, global preservation, allocation behavior, ownership effects, and the meaning of returned bit patterns.

## Acceptance examples

These are conditional deductions from static evidence, not executed tests.

### Distinct shared-integer read values

If the three reads yield 1, 2, and 3 in order, and arithmetic and addresses are valid, the six halfword clears target:

\[
192,\quad64,\quad0x100000,\quad0x80000,\quad0x100000,\quad0x80000.
\]

Using one value for all six destinations would not match the displayed value acquisition.

### Argument-derived truncation

If the argument-derived run is reached, arithmetic has the specified bit-pattern interpretation, and destinations do not overlap, \(128P\) receives four \(H\) payloads followed by four zeros. \(64P\) receives \(A\), followed by seven \(B\) payloads.

If \(P\) is odd, the halfword payload at \(P\) is 0x8000. This does not establish that an odd-address halfword access succeeds.

### Shared clear followed by mutation

If a dependency changes the auxiliary shared word after its later clear but before the next displayed read, subsequent calculations use the newly read value, not an assumed zero.

Likewise, a later fresh selector-global read uses the value present at that read rather than a previously captured selector.

### Repeated-access observation

For ordinary storage, the representation alone does not require an external observer to distinguish every repeated zero store. If the actual memory semantics expose individual writes, a trace must retain the relevant repeated writes and their order.

### Loop transition

If \(V=0x12C00000\), the first loop payload is 0x4B; subsequent loop payloads are zero. A selector of 7 chooses destination 0x18, while a later fresh selector of 9 chooses 0x1A.

If all operations continue completing normally, the loop does not return.

## Uncertainties

The following remain **documented_only**:

- Application intent and subsystem meaning.
- Architecture, byte order, alignment, address validity, and fault handling.
- Signed-overflow and signed-shift interpretation.
- Exact widths and overlap relationships of incompletely declared labeled globals.
- Dependency identities, signatures, effects, and resource behavior.
- Origins and validity of implicit entry and additional result-register values.
- External observability, concurrency, reentrancy, and memory-order guarantees.
- Whether every displayed region corresponds faithfully to executable behavior.
- Behavior of omitted regions and a fully resolved per-call trace.

## Evidence

This contract uses only the supplied static representation. Established evidence consists of represented widths, expressions, access sequencing, distinct shared reads and writes, dependency-result consumption, and the unconditional final loop.

Arithmetic examples are deductions under their stated conditions. Application-level intent is not established. Reports of omitted regions and overlapping symbols limit interpretation; they do not establish semantic purpose or exact alias relationships.

No implementation access, dependency-body inspection, runtime observation, or runtime tests have been performed.
