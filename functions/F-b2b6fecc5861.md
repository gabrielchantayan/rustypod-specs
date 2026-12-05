<!-- Trusted provenance: F-b2b6fecc5861; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-b2b6fecc5861

## Purpose

F-b2b6fecc5861 performs an ordered prefix of indirect calls and memory accesses, then enters an unconditional repeating cycle of calls and byte writes. The supplied representation contains no normal return.

Its application-level purpose is **documented_only**. Repeated clearing and derived-address updates suggest initialization followed by persistent activity, but do not establish a device, protocol, scheduler, reset service, or synchronization mechanism.

This contract separates:

- **Established static evidence:** represented accesses, widths, data dependencies, and ordering.
- **Inferred intent:** possible interpretations, not acceptance requirements.
- **Unknowns / documented_only:** facts requiring dependency implementations, a memory map, a verified calling convention, or execution evidence.

Every described effect is conditional on execution reaching it, preceding calls returning, and the relevant accesses being supported by the environment. No runtime tests have been performed.

## Interface

### Explicit arguments

| Position | Represented width | Visible use |
|---|---:|---|
| First | 32 bits | No explicit use. |
| Second | 32 bits | No explicit use. |
| Third | Address subjected to 32-bit arithmetic | Direct halfword destination and numeric basis for scaled destinations and call arguments. |
| Fourth | 16 bits | Repeated initial halfword-store value. |

Let \(P\) denote the third argument’s numeric address and \(V\) the fourth argument’s 16-bit pattern. Let \(L_{16}\) and \(L_8\) mean retention of the low 16 and low 8 bits.

Multiplication of \(P\) scales its numeric address. It is not ordinary element indexing relative to an established buffer.

### Implicit inputs

The body additionally depends on:

- An incoming 32-bit machine value, initially shifted left four bits.
- An incoming signed 16-bit machine value, denoted \(R\), initially shifted left five bits.
- Incoming link-related state determining the first indirect-call target.
- Secondary result channels from calls, including address-bearing values.
- Global and derived-address memory observations.

The four explicit arguments therefore do not determine the complete behavior.

For clarity, this contract assigns descriptive labels to five global locations:

- **Clearing-source global:** supplies three early address samples.
- **Repeated-zero global:** receives five explicit zero assignments.
- **Sampled-state global:** receives zero in two regions and is explicitly read three times.
- **Direct-base global:** is explicitly read three times as a numeric address base.
- **Published-result global:** receives a right-shifted dependency result.

These labels identify represented roles, not verified independent storage objects. Global overlap remains possible.

### Outputs, ownership, and preconditions

There is no explicit result value. If the prefix completes and tail dependencies continue returning, execution continues indefinitely.

No explicit allocation, release, ownership transfer, pointer-lifetime guarantee, bounds validation, or null validation is established. Unknown calls may allocate, release, retain addresses, modify globals, or transfer control elsewhere.

Successful progress requires valid call targets, compatible calling conventions, suitable incoming state, and supported memory accesses with the required permissions and alignment. A non-null \(P\) is insufficient: some later destinations are statically numeric zero.

## Behavior

### Arithmetic and access interpretation

Address-bearing calculations are represented through 32-bit quantities. Direct accesses include 8-bit bytes, 16-bit halfwords, and 32-bit words. Some call results are represented as 64 bits, with their low and high 32-bit halves consumed separately.

Under a 32-bit machine-bit-vector interpretation, address arithmetic retains 32 bits and narrow stores retain their destination width. This does not establish portable semantics for displayed signed shifts or overflowing signed multiplication. Target arithmetic remains **documented_only** where those distinctions matter.

Unsigned right shifts are logical. Masks such as 0x00FFFFFF and 0x3FFFFFFF precede their associated shifts and must remain part of the calculation.

Endianness is unknown. Access widths and stored patterns are established; their byte ordering is not independently verified.

### Initial calls and halfword writes

Four calls precede the first direct store:

1. The first receives \(2P\) and the incoming 32-bit machine value shifted left four bits.
2. The second shows no explicit arguments.
3. The third receives \(2P\) in both shown argument positions.
4. The fourth shows no explicit arguments.

A call without shown arguments may still consume register state or memory.

The subsequent halfword-write events are:

| Ordered group | Destinations and values |
|---|---|
| Initial pair | \(2P \leftarrow V\), then \(P \leftarrow L_{16}(32R)\). |
| First scaled pair | \(128P \leftarrow V\), then \(64P \leftarrow L_{16}(32R)\). |
| Next three pairs | Each writes \(V\) at \(128P\), then \(L_{16}(128P)\) at \(64P\). |
| Final four pairs | Each writes zero at \(128P\), then \(L_{16}(128P)\) at \(64P\). |

These are eighteen individual ordered stores. Repeated or aliasing destinations do not permit their collapse. No original halfword read at \(P\) precedes its overwrite.

### Three observations of the clearing-source global

The early global-derived clearing sequence has **three global reads before its first store**, not one shared sample.

Let \(A_1,A_2,A_3\) denote their values in read order:

1. \(A_1\) is retained for the final four halfword stores.
2. \(A_2\) determines the destination scaled by 32.
3. \(A_3\) determines the first destination, scaled by 64.

The six halfword zero stores then target, in order:

\[
64A_3,\quad 32A_2,\quad
2^{20}A_1,\quad 2^{19}A_1,\quad
2^{20}A_1,\quad 2^{19}A_1.
\]

No intervening dependency call is represented between these reads. Nevertheless, the representation establishes separate observations; concurrent activity or externally changing storage may make them differ.

The repeated-zero global is then assigned zero. Call chains and further clearing regions contain four additional assignments to that same represented global, for five total. Their storage width is not independently established.

The intervening calls include four-zero and two-zero argument sets, duplicated return-derived arguments, a result supplied both directly and shifted left eight bits, and separate uses of low and high halves of represented 64-bit results.

### Return-derived halfword regions

Several successive regions form a 32-bit base \(H\) by shifting a call result’s high 32-bit half left 16 bits. Related operations occur before and after dependency chains.

Established destination forms include:

- \(2H\).
- \(H\).
- \(H+((H\mathbin{\&}0x00FFFFFF)\gg14)\).
- \(256H\).
- A call-produced offset plus \(256H\).

The first such region writes zero at \(2H\), zero at the masked-offset destination, then writes \(L_{16}(4H)\) at \(2H\) and \(L_{16}(256H)\) at \(H\). Later regions use newly derived bases and retained halfwords, including writes separated from related operations by calls.

One offset-store value is formed by masking a retained base with 0x3FFFFFFF, shifting right 20 bits, shifting left 15 bits, and retaining 16 bits. It must not be classified as zero solely because the original base’s low halfword is zero.

Under the bit-vector interpretation, \(H\) has sixteen low zero bits. Consequently, \(L_{16}(H)\) and low-halfword truncations of further left shifts of \(H\) are zero. This simplifies values, not accesses.

A later region forms

\[
K=(H\mathbin{\&}0x00FFFFFF)\gg8.
\]

It writes a retained call-result halfword at \(2K\), then a retained halfword at \(K\). Additional pairs write at \(2H\) and \(H\), followed by repeated clearing at destinations obtained from \(H\gg16\), scaled by \(2^{23}\) and \(2^{22}\).

### Zero-derived and secondary-result clearing

Another region explicitly sets its retained arithmetic inputs to zero. Under the represented value model, it performs twelve halfword zero stores at numeric address zero:

- Two repeated pairs.
- A pair scaled by 256 and 128.
- A pair scaled by \(2^{27}\) and \(2^{26}\).
- Two further pairs scaled by 256 and 128.

Calls occur during the preparation of this region, but no represented reassignment makes those retained arithmetic inputs nonzero.

Subsequent clearing uses a primary dependency-produced address for one pair of halfword zero stores. Four secondary-result addresses follow: the first three each receive two pairs; the fourth receives one pair. Each pair targets twice the numeric address and then the address itself.

At the end of this portion, the sampled-state global receives its first zero assignment.

### Byte-selected updates and word accesses

A long region alternates calls with byte and word operations. Its recurring selector mechanism reads an unsigned byte from a computed address and writes one byte at that byte’s numeric value plus 0x11.

For this mechanism alone, destinations range from 0x11 through 0x110 inclusive. The selector is not established to index an allocated object.

Stored byte values include zero, truncated shifted call results, low bytes of word loads, and low bytes after logical right shifts of retained words. Selector source addresses include scaled return values plus one and addresses derived from earlier selectors. A later selector read is a new observation, even when its source address matches an earlier one.

Word accesses frequently use displacement 0x14, but with differing numeric scaling factors. Other represented layouts include word displacement 0x04, byte displacements 0x01, 0x11, and 0x1C, and dependency arguments twelve bytes beyond a derived word base. These facts do not establish a common structure or allocation.

Direct paired byte writes also occur at a retained base plus 0x11 and then plus one. Those operations are distinct from byte-selected writes.

### Three observations of the direct-base global

The direct-base global is not merely another selector byte. Its represented value is used directly as a numeric address base; its declaration width is unavailable.

Its three reads have distinct roles:

1. **First observation:** supplies a retained base for a byte zero store at base plus 0x11. That retained value also feeds subsequent dependency arguments and a later selector-source calculation.
2. **Second observation:** much later, after intervening calls, supplies the destination base for a byte store at base plus 0x11. The stored byte comes from the second sample of the sampled-state global described below.
3. **Third observation:** after further calls, supplies another retained base. A byte is written at this base plus 0x11; after an additional five-call chain, a 32-bit word is read at **64 times this same retained base**.

The word read uses the third observation without another direct-base-global read. Its result, denoted \(X\), is stored as a word at \(4X+0x14\) and later reused in another word store.

The 0x11–0x110 destination bound for byte selectors does not apply to these direct-base-global writes.

### Three observations of the sampled-state global

The sampled-state global has two explicit zero assignments and three explicit reads. Calls separate assignments from later reads, so no read is guaranteed to observe zero.

- **First sample, \(S_1\):** taken in an earlier word-update region, after a result-derived word store. It is retained across dependency calls and subsequently supplies \(S_1\ll5\) to a 32-bit store at a later result-derived destination \(4T+0x14\).
- **Second sample, \(S_2\):** taken after the second zero assignment, a five-call chain, and a zero word store at a result-derived destination. It is retained across further calls. Its low byte is written using the second direct-base observation; \(L_8(S_2\gg22)\) is written using the third. Dependency arguments also use \(S_2\ll2\) and \(S_2\gg6\).
- **Third sample, \(S_3\):** a later fresh read, after the word read producing \(X\) and the store at \(4X+0x14\). It determines a retained destination \(2^{25}S_3+0x14\). After a five-call chain, that destination receives the retained word \(X\).

Neither \(S_1\) nor \(S_2\) substitutes for \(S_3\). Conversely, the later store of \(X\) does not reread its word source after the intervening calls.

### Fixed and computed word reads involving 0x44

Three explicit reads access the **fixed word location at numeric address 0x44**:

1. At a late retained word base, the function first loads a word and shifts it left ten bits, then writes byte 8 at that base plus 0x11. A fresh word read from 0x44 supplies an argument to the following call.
2. After that call and four subsequent calls, byte 5 is written at the same retained base plus 0x11. Another fresh word read from 0x44 supplies an argument to the next call.
3. Much later, after the direct-base and sampled-state observations described above and additional byte updates, a third fresh word read from 0x44 supplies a word store at \(8Q+0x14\), where \(Q\) is a dependency-produced 32-bit value.

These are separate observations, not one retained word.

For the third-read region, retain

\[
D=(Q\mathbin{\&}0x3FFFFFFF)\gg20.
\]

Following another five-call chain, a word is read at **computed address \(D+0x44\)** and stored at another result-derived destination \(4T+0x14\). This is a separate access from all three fixed-location reads. It coincides with numeric address 0x44 only when \(D=0\). Under the unsigned interpretation, \(D\) ranges from zero through 0x3FF.

### Remaining late publication and repeating tail

Additional late effects include paired word loads from derived bases, dependency arguments twelve bytes beyond those bases, fresh selector reads, and result-derived word stores.

The published-result global receives an unsigned dependency result shifted right 18 bits. The assigned value is between zero and 0x3FFF inclusive; the global’s declaration and storage width remain unknown. Calls consume that retained value and shifted derivatives. A subsequent independently obtained result is also shifted right 18 bits, without another explicit assignment to that global.

Before the final cycle, a selector byte is read from numeric address one. A byte store at selector plus 0x11 receives the low byte of a dependency result shifted left two bits.

Each final cycle contains:

- Five calls.
- A fresh selector-byte read from numeric address one.
- One byte store at the newly selected address plus 0x11.
- Five further calls.

The first call consumes a retained shifted result and the previous selector shifted left 18 bits. The first cycle’s byte value is the low byte of the retained pre-cycle shifted result logically shifted right 22 bits.

At the end of the cycle, the next call-input value is obtained by shifting the final call result left two bits, while the retained byte-production value is explicitly set to zero. Thus all subsequent in-cycle byte stores contain zero. Their destinations remain freshly selected.

There is no visible exit condition, delay, iteration bound, completion publication, or normal return.

## Side effects

Established direct effects are ordered memory reads and writes, global assignments, indirect calls, and persistent tail execution.

Repeated accesses remain observable even when their values or destinations coincide. The representation does not establish atomicity, volatility, synchronization, idempotence, reentrancy, or thread safety.

No error code, exception handler, rollback, bounds check, or invalid-address recovery path is visible. A fault or nonreturning dependency can prevent every later effect. The contract does not prescribe an invented fallback.

## Dependencies

Only F-b2b6fecc5861 has a resolved function identity in the supplied map.

**F-U001** and **F-U002** denote the unresolved first and second call occurrences. These are opaque occurrence references, not verified identities or evidence that later calls reach the same implementations. Remaining indirect calls are likewise unresolved.

Their effective inputs, result conventions, memory effects, global preservation, pointer retention, allocation or release behavior, and control-transfer behavior are **documented_only**. Calls cannot be replaced by no-ops merely because their ordinary results appear unused.

## Acceptance examples

These are conditional static examples, not executed tests.

### Initial writes

With supported accesses, returning initial calls, \(V=0xBEEF\), and \(R=3\), the first four halfword stores are:

- 0xBEEF at \(2P\).
- 0x0060 at \(P\).
- 0xBEEF at \(128P\).
- 0x0060 at \(64P\).

Aliasing does not remove any event. For \(P=0\), all initial destinations coincide at zero without a visible rejection check.

### Three early global samples

If the clearing-source reads yield \(A_1=1,A_2=2,A_3=3\), the six zero-store destinations are 192, 64, 0x100000, 0x80000, 0x100000, and 0x80000. Using one sample for all six would violate the represented read dependencies.

### Selector versus direct base

A selector byte of 7 selects address 0x18. A direct-base sample of 0x1000 selects address 0x1011, without an intervening selector-byte load.

If the third direct-base sample is 0x3000, its later word source is 0xC0000, even if calls subsequently change the global.

### Retained state and fresh state

If \(S_1=3\), its later shifted word value is 0x60 despite subsequent global changes.

If \(S_2=0x004000AB\), its two byte values are 0xAB and 1. If the later \(S_3=2\), the retained-\(X\) store destination is 0x04000014, not a destination calculated from \(S_2\).

### Independent 0x44 observations

If the fixed reads yield 0x11, 0x22, and 0x33, the two calls receive their respective first and second observations, and the later word store receives 0x33.

If \(D=4\), the subsequent computed read is from 0x48, not 0x44.

### Tail persistence

If all tail calls return, execution continues indefinitely. After the first iteration, in-cycle byte values are zero, but selector changes may change destinations. Returning normally after a fixed cycle count would not match the representation.

## Uncertainties

The following remain **documented_only**:

- Application semantics and validity of the recovered function boundary.
- Actual calling convention, incoming-state requirements, and secondary-result conventions.
- Dependency identities and implementations.
- Undeclared global widths, overlap, and aliasing.
- Endianness, alignment requirements, memory-map meaning, and fault behavior.
- Signed-overflow and signed-shift behavior beyond the stated bit-vector interpretation.
- Ownership, lifetime, concurrency, and external memory-change rules.
- Behavior absent from the supplied representation and whether actual execution reaches the tail.

These unknowns do not erase established fresh reads, retained values, access widths, or represented ordering.

## Evidence

This contract uses only the supplied static representation. No runtime tests, execution traces, dependency implementations, independently verified memory map, or verified calling convention were supplied.

The representation directly supports the three early clearing-source reads, three direct-base reads, three sampled-state reads, three fixed-location word reads at 0x44, subsequent computed-offset word read, ordered stores, and unconditional tail.

Notices report omitted unreachable regions, overlapping global symbols, and altered dead-code processing. Those notices limit confidence in recovered boundaries, types, and application interpretation; they do not establish additional behavior. No snapshot hash is asserted here.
