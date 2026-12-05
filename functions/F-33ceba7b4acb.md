<!-- Trusted provenance: F-33ceba7b4acb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-33ceba7b4acb

## Purpose

F-33ceba7b4acb performs an ordered sequence of indirect calls, global accesses, and byte-, halfword-, and word-sized memory operations, followed by an unconditional repeating sequence. No normal return path is displayed.

Application-level purpose is **documented_only**. The access patterns could reflect initialization or control activity, but no device, protocol, object model, or subsystem meaning is established.

This contract distinguishes:

- **Established static evidence:** displayed access widths, evaluation order, captured values, result dependencies, and unconditional repetition.
- **Inferred intent:** possible initialization, reset, or state publication. These interpretations impose no behavioral requirements.
- **Unknowns:** actual dependency contracts, complete entry convention, address-space semantics, and fidelity of the supplied representation.

Every described operation is conditional on execution reaching it, preceding calls returning, and preceding accesses completing.

## Interface

### Explicit inputs and hidden entry state

| Input position | Displayed representation | Direct use |
|---|---|---|
| First | 32-bit opaque value | None displayed. |
| Second | 32-bit opaque value | None displayed. |
| Third | Pointer to a signed 16-bit element | Numerical address used in arithmetic, calls, and halfword stores. |
| Fourth | 16-bit opaque value | Repeated opening halfword-store value. |

The third input is not established to identify an array. Multiplication of its numerical address is not pointer-relative element indexing.

Additional incoming state is required:

- A 32-bit register value used after a left shift by four.
- A signed 16-bit register value used after a left shift by five and halfword narrowing.
- A link-like register value used to calculate the first indirect target.

Unused explicit inputs do not establish independence from the underlying calling environment.

### Outputs, termination, and prerequisites

No explicit return value or normal return is displayed. If uninterrupted, execution reaches an infinite loop. Outputs are the ordered memory-access and call trace, not a returned object or final memory snapshot.

Progress through any prefix requires valid executable targets, a compatible calling convention, suitable hidden entry state, accessible memory for each reached access width, and any platform-required alignment. Address zero, address one, and other low addresses are accessed without displayed validation.

There is no complete caller-responsibility contract. In particular, memory accessibility alone is insufficient, and dependency ownership and lifetime obligations remain unknown.

## Behavior

### Arithmetic, widths, and notation

A byte store retains eight bits; a halfword store retains sixteen; a word store retains thirty-two. Paired results expose separate low and high 32-bit portions; this does not establish an actual numerical 64-bit return convention.

The arithmetic descriptions below use a **conditional 32-bit machine-bitvector interpretation**: left shifts and address multiplication retain the low thirty-two bits. This is not a claim that signed shifts, signed overflow, or pointer conversion have portable language semantics. Unsigned right shifts select bits without sign extension.

For readability:

- \(A\): numerical third-input address.
- \(V\): fourth-input halfword.
- \(\operatorname{low16}(x)\), \(\operatorname{low8}(x)\): narrowing to the stated width.
- \(J(B)=((B\mathbin{\&}0x00ffffff)\gg14)\).
- \(B_1\) through \(B_6\): six successively captured, call-derived addresses, each formed by shifting a particular returned high word left by sixteen.

These mathematical names are descriptive, not additional inputs.

Global locations receive neutral labels:

| Label | Established role |
|---|---|
| G | 32-bit address seed evaluated three times near entry. |
| R | Reset-associated location assigned zero five times. |
| N | Repeatedly accessed word-sized location: two assignments and three reads. |
| S | Selector-associated global evaluated three times. Its storage width is unresolved. |
| T | Location assigned an unsigned call result shifted right by eighteen. |
| L | Word at fixed address 68, evaluated separately on three occasions. |

These labels do not establish disjoint storage. Symbol-overlap annotations leave aliasing unresolved.

### Opening calls and eighteen halfword stores

Four indirect calls precede the first explicit store. In order, their displayed arguments are:

1. Twice \(A\), and the hidden 32-bit value shifted left by four.
2. No displayed arguments.
3. Twice \(A\) in both argument positions.
4. No displayed arguments.

Let \(H\) be the hidden signed halfword shifted left by five and narrowed, and \(K=\operatorname{low16}(128A)\). The subsequent halfword writes are:

| Order | Destination | Value |
|---|---:|---|
| 1 | \(2A\) | \(V\) |
| 2 | \(A\) | \(H\) |
| 3 | \(128A\) | \(V\) |
| 4 | \(64A\) | \(H\) |
| 5–10 | Three alternating pairs: \(128A\), \(64A\) | \(V\), \(K\) |
| 11–18 | Four alternating pairs: \(128A\), \(64A\) | Zero, \(K\) |

No calls intervene within this store sequence. Repeated writes remain distinct even when addresses and values coincide.

### Three seed evaluations and first three assignments to R

G is evaluated **three separate times before the six following stores**:

1. The first value is captured for the final four destinations.
2. The second value is captured for the destination scaled by 32.
3. The third evaluation supplies the first destination, scaled by 64.

If those evaluations yield \(g_1,g_2,g_3\), the ordered halfword-zero destinations are:

\[
64g_3,\quad32g_2,\quad2^{20}g_1,\quad2^{19}g_1,\quad
2^{20}g_1,\quad2^{19}g_1.
\]

There are no displayed calls between these evaluations and stores. Nevertheless, three evaluations are established; one shared seed read is not an equivalent access trace.

The first three zero assignments to R occur as follows:

1. **R assignment 1:** immediately after these six stores.
2. Four indirect calls follow: a four-zero-argument call, a no-argument call, a two-zero-argument call, and another no-argument call. **R assignment 2** follows.
3. Eight further calls occur. Their dependencies include a returned word passed both shifted left by eight and unchanged, another returned word forwarded with zeros, and a later returned word supplied twice. **R assignment 3** follows.

No reads of R are displayed.

### Six call-mediated halfword groups

The six groups below occur after R assignment 3 and before R assignment 4. Each base is captured from a particular paired-result high word shifted left by sixteen. Later calls do not cause a fresh evaluation of that captured base.

The producing call chains forward low and high result portions separately. They also pass high portions shifted by nineteen, two, or sixteen. Alternating chains use additional captured expressions shifted by eighteen, twenty-one, twenty-five, or twenty-eight. These argument transformations do not establish the callees as arithmetic services.

#### First and second bases

Before the first group, a four-zero-argument call and subsequent calls produce two successive paired results. The second result’s high word supplies \(B_1\). Further calls forward an intervening word before the stores.

The first group writes, in order:

| Destination | Halfword value |
|---|---|
| \(2B_1\) | Zero |
| \(B_1+J(B_1)\) | Zero |
| \(2B_1\) | \(\operatorname{low16}(4B_1)\) |
| \(B_1\) | \(\operatorname{low16}(256B_1)\) |

The next chain consumes transformed values of \(B_1\), including shifts by twenty-one, eighteen, and eight. It forwards a paired result together with the captured eighteen-bit-shifted expression, then uses that expression shifted farther by twenty-eight and twenty-five. A subsequent paired result’s high word supplies \(B_2\); additional word-forwarding calls precede its stores.

The second group writes:

| Destination | Halfword value |
|---|---|
| \(2B_2\) | Zero |
| \(B_2+J(B_2)\) | The previously captured \(\operatorname{low16}(256B_1)\) |
| \(2B_2\) | Zero |
| \(B_2\) | \(\operatorname{low16}(256B_2)\) |

The carried halfword is not reloaded from the first group’s destination.

#### Third base and selected nonzero halfword

Calls using transformed \(B_2\), followed by two paired-result stages and word-forwarding calls, establish \(B_3\). Its first two stores are:

- \(\operatorname{low16}(B_3)\) at \(2B_3\).
- The captured \(\operatorname{low16}(256B_2)\) at \(B_3+J(B_3)\).

Two calls then intervene: one receives \(B_3\), and a following no-argument call supplies an offset word \(O_3\).

The next halfword value is selected from the captured word used to form this group:

\[
M=\operatorname{low16}
\left(
\left((B_3\mathbin{\&}0x3fffffff)\gg20\right)\ll15
\right).
\]

The ordered stores are \(M\) at \(256B_3+O_3\), then \(\operatorname{low16}(256B_3)\) at \(256B_3\).

Under the conditional 32-bit interpretation, \(M\) is either zero or 32768, according to bit twenty of \(B_3\). It is **not necessarily zero**.

#### Fourth, fifth, and sixth bases

The offset \(O_3\) participates in the next call chain: its shifts by nineteen and sixteen are passed alongside \(B_3\) shifted by eight. Further paired-result forwarding and shifted captured expressions establish \(B_4\).

Each remaining group has two stores before two offset-producing calls, followed by an offset-destination store and a base-scaled store:

| Group | First store | Second store | After calls produce offset \(O_i\) | Final store |
|---|---|---|---|---|
| Fourth | Zero at \(2B_4\) | \(\operatorname{low16}(256B_3)\) at \(B_4+J(B_4)\) | Zero at \(256B_4+O_4\) | \(\operatorname{low16}(1024B_4)\) at \(256B_4\) |
| Fifth | Zero at \(2B_5\) | \(\operatorname{low16}(1024B_4)\) at \(B_5+J(B_5)\) | Zero at \(256B_5+O_5\) | \(\operatorname{low16}(256B_5)\) at \(256B_5\) |
| Sixth | Zero at \(2B_6\) | \(\operatorname{low16}(256B_5)\) at \(B_6+J(B_6)\) | Zero at \(256B_6+O_6\) | \(\operatorname{low16}(256B_6)\) at \(256B_6\) |

Each offset comes from a call following a call that receives that group’s base. The fifth-base chain depends on \(O_4\) and \(B_4\); the sixth-base chain depends on \(O_5\) and \(B_5\). They are not independent address acquisitions.

Because every \(B_i\) has sixteen zero low bits under the conditional model, all narrowed base-derived values in these tables are zero. This simplification does not apply to \(M\) or to narrowed offset results.

### Final halfword cleanup and R assignments 4–5

After the sixth group, let \(C=(B_6\mathbin{\&}0x00ffffff)\gg8\). The next halfword stores are:

1. \(\operatorname{low16}(O_6)\) at \(2C\).
2. The captured \(\operatorname{low16}(256B_6)\) at \(C\).
3. \(\operatorname{low16}(O_6)\) at \(2B_6\), then zero at \(B_6\).
4. The same pair at \(2B_6\), then \(B_6\), again.

With \(U=B_6\gg16\), four further halfword-zero stores alternate between \(2^{23}U\) and \(2^{22}U\). **R assignment 4** follows.

A sequence of calls receives expressions derived from explicitly zeroed working values. The subsequent twelve halfword stores all have destination zero and value zero. They remain twelve distinct stores. **R assignment 5** follows.

Later calls produce:

- One primary result-address group: zero at twice its address, then zero at its address.
- Three secondary-output groups: four zeros each, alternating twice the address and the address.
- A fourth secondary-output group: two zeros, at twice the address and the address.

Secondary-output validity and calling convention are unresolved.

### Byte-selected activity and word accesses

The next portion begins with **N assignment 1**, a zero assignment derived from a known-zero word.

A long sequence of indirect-call chains then separates byte and word accesses. A recurring operation reads an unsigned selector byte and writes at the numerical address selector plus seventeen. Such destinations range from seventeen through 272 inclusive. The selector is not a word-sized pointer.

Other stores use full-width bases plus one or seventeen. These are distinct from byte-selected destinations. Word values used for byte stores are narrowed, sometimes after unsigned shifts by twenty-two or masked shifts by twenty.

Many write pairs have call chains between them. Selector memory is read again rather than assumed stable. Some sequences instead retain a captured selector or word for later call arguments. Calls may alter the memory used by subsequent evaluations.

Word operations use individually observed displacements, particularly twenty, and scales including four, eight, sixteen, 128, 512, and 4096. Common offsets do not establish one shared structure layout. Additional observed displacements include one, seventeen, twenty-eight, and sixty-eight.

### Ordered global and fixed-address dependencies

The following events distinguish captured state from fresh evaluations. Their ordering is established even though intervening call identities are unresolved.

1. **S read 1:** during the long byte-update sequence, S is captured and zero is written at that captured value plus seventeen. The captured value survives intervening calls: it is supplied repeatedly as an argument, later shifted left by two for a call, and eventually used to locate a fresh selector byte at twice the captured value plus one.

2. **N read 1:** after further byte and word operations, N is captured. Calls intervene before a word store writes the captured value shifted left by five at four times a returned address plus twenty. The store does not reread N.

3. **L read 1:** after a word read through a full-width base and a byte store of eight at that base plus seventeen, the word at address 68 supplies an argument to a call.

4. **L read 2:** five calls after the preceding call begins, the same full-width byte destination is assigned five. The word at address 68 is freshly evaluated for another call. Its value need not equal the first evaluation.

5. **N assignment 2:** following further word and byte activity, including a call-mediated write of a captured word shifted right by twenty-two, N is assigned zero.

6. Five calls follow. A zero word is stored at four times a returned value plus twenty. **N read 2** then captures N. Another five-call chain intervenes before **S read 2**, whose current value plus seventeen receives the low byte of that captured N value. The captured N value also supplies shifted call arguments, including shifts left by two and right by six.

7. After intervening calls, **S read 3** captures S again. Its value plus seventeen receives the low byte of the same captured N value shifted right by twenty-two. This S evaluation is not merged with S read 2.

8. Five more calls intervene before a word is read at sixty-four times the value captured by S read 3. Let that word be \(X\). A word store writes \(X\) at \(4X+20\).

9. **N read 3** then supplies a new value. Its multiplication by \(2^{25}\) is captured across another five-call chain; the resulting address plus twenty receives \(X\). This is neither N read 2 nor a guaranteed zero.

10. Later, **L read 3** supplies a word store at eight times a returned value plus twenty. Following another call chain, a separate word read at a derived displacement plus 68 supplies another store. That derived read is not inherently a fourth fixed-address evaluation of L.

11. Still later, **T is assigned** an unsigned returned word shifted right by eighteen. Its resulting range is zero through 16383. Calls receive the captured shifted result; no reread of T is displayed.

These are direct operations only. Dependencies and aliased indirect stores may produce additional global effects.

### Terminal loop

Before loop entry, a byte is read from address one. A call-derived word shifted left by two supplies a byte store at selector plus seventeen. That shifted word is saved.

Each iteration has two chains of five calls. The first chain begins with the carried word and the previously captured selector shifted left by eighteen.

Between chains, the function freshly reads the byte at address one and stores the low byte of the saved word shifted right by twenty-two at the new selector plus seventeen. The first chain’s final result, shifted left by two, supplies the second chain’s first argument.

At iteration end:

- The second chain’s final result shifted left by two becomes the next carried word.
- The saved word becomes zero.
- The newly read selector is retained for the next iteration.

Thus the first loop-body byte store uses the pre-loop saved word; every later loop-body byte-store value is zero. Destinations may still change. No exit, delay, limit, or failure branch is displayed.

## Side effects

Direct effects include ordered repeated stores, global assignments, fresh global evaluations, selector rereads, and indirect calls. Equal final memory contents do not establish equivalent behavior.

No atomicity, volatile semantics, barriers, synchronization, thread safety, or reentrancy guarantee is established. Byte order and overlapping-access consequences are **documented_only**.

No explicit allocation, release, ownership transfer, or reference-count protocol is identified. Dependencies are not assumed to avoid such effects or to preserve storage lifetime.

There is no displayed validation, error result, rollback, or cleanup-on-failure path. An invalid target or inaccessible address can interrupt execution after earlier effects.

## Dependencies

The only supplied opaque function ID is F-33ceba7b4acb. No opaque IDs identify its indirect callees; no additional identities are invented.

Calls display zero through four arguments. Results are used as words, paired portions, addresses, offsets, and secondary register outputs. Similar target-calculation patterns do not prove identical targets or conventions.

No dependency is assumed to return, preserve globals, preserve selector memory, preserve pointed-to storage, or own or release memory.

## Acceptance examples

These are conditional static examples, not executed tests.

### Opening scaling

With \(A=4096\), \(V=4660\), and hidden signed halfword three, the first four halfword stores are 4660 at 8192, 96 at 4096, 4660 at 524288, and 96 at 262144. Here \(K=0\), so the final four alternating pairs write zero to both scaled destinations. The preceding repeated stores remain required.

### Separate seed evaluations

If G’s three evaluations yield one, two, and three, the six zero-store destinations are 192, 64, 1048576, 524288, 1048576, and 524288. Substituting one captured seed for all destinations changes the contract.

### Selected halfword versus explicit zero

Under the conditional arithmetic model, let \(B_3=0x00100000\) and \(O_3=6\). The third group writes 32768 at address \(0x10000006\), then zero at \(0x10000000\). Corresponding offset stores in groups four through six explicitly write zero.

### Captured and fresh globals

If N read 2 yields \(0x00400001\), later dependency mutation of N does not change the captured byte values: S read 2’s destination receives one, and S read 3’s destination receives one. If those S evaluations yield seven and nine, their destinations are 24 and 26. N read 3 remains a separate evaluation.

### Separate low-address words

If L’s first two reads yield different words, the two calls receive those respective values. The later word store uses L read 3, not either earlier capture.

### Loop transition and failure

If the saved pre-loop word is \(0x00400000\) and each loop selector is twelve, the first loop-body store writes one at address 29; later loop-body stores write zero there.

If an earlier access fails, no later behavior or rollback is promised.

## Uncertainties

The following remain **documented_only**:

- Application purpose and representation fidelity.
- Full calling convention and hidden-entry requirements.
- Indirect identities, secondary-output conventions, and dependency effects.
- Actual address width, signed arithmetic semantics, alignment, and byte order.
- Global widths not resolved by typed accesses, and symbol or indirect-access aliasing.
- Low-address validity and special memory semantics.
- Ownership, lifetime, concurrency, interrupts, and memory ordering.
- Whether a dependency prevents further execution.

Annotations about omitted unreachable regions do not establish additional executable behavior.

## Evidence

This contract relies exclusively on the supplied static representation. The prior draft and feedback are not independent behavioral authority.

Established evidence includes the eighteen opening stores; three ordered seed evaluations; five assignments to R; two assignments and three reads of N; three reads of S; three separate fixed-address reads of L; six detailed halfword groups; the selected potentially nonzero halfword; and the terminal loop’s first-iteration transition.

No runtime execution or runtime tests have been performed.
