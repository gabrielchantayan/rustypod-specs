<!-- Trusted provenance: F-363fc3dbed11; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-363fc3dbed11

## Purpose

F-363fc3dbed11 performs an ordered sequence of indirect calls, memory reads, memory writes, and global-state updates, followed by an unconditional loop containing further calls and byte writes.

No application-level purpose or successful completion condition is established. Initialization, reset, and hardware programming are possible interpretations, not contractual intent.

The established contract is trace-oriented. Access widths, repeated accesses, retained samples, and call boundaries matter. Two accesses to the same address are not interchangeable merely because their address expressions match. Conversely, distinct expressions may alias; no separation between calculated destinations is established.

All obligations below are conditional on execution reaching the relevant point, preceding calls returning, and memory accesses completing.

## Interface

### Explicit arguments

| Position | Represented width or type | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit use in the supplied body. |
| Second | 32-bit opaque value | No explicit use in the supplied body. |
| Third | Pointer with a signed 16-bit pointee type | Used as an address and numerically scaled to form other addresses. |
| Fourth | 16-bit opaque pattern | Used in the initial halfword stores. |

The third argument does not establish an array or object layout. Providing one writable halfword is insufficient: destinations include numerical multiples of the pointer value, not merely nearby offsets.

### Additional entry state

The representation also consumes:

- Incoming control state used to select the first indirect target.
- An additional integer shifted left by four for an entry-call argument.
- An additional signed 16-bit value shifted left by five for early stores.
- Global values used as multipliers, addresses, and payloads.
- Ordinary call results, represented 64-bit results, and additional post-call register state.

How the unexplained incoming state is supplied is **documented_only**. A complete portable four-argument calling convention cannot be established.

### Outputs, ownership, and preconditions

The represented return type is void, but the visible terminal path has no normal return. Outputs are memory effects, global updates, and dependency interactions. No success result, error result, or completion notification is established.

No allocation, release, ownership transfer, or retained-pointer lifetime is explicitly identifiable. Unresolved callees may nevertheless allocate, release, retain addresses, or modify shared storage.

Uninterrupted execution requires executable indirect targets and support for every calculated access, including low-address accesses and halfword stores to numerical address zero. Alignment, mapping, and execution permissions are environmental preconditions, not checks performed here.

## Behavior

### Widths and notation

Direct accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Some call results are represented as 64 bits and divided into low and high 32-bit components.

Let:

- \(P\) be the numerical third-argument address.
- \(V\) be the fourth argument’s 16-bit pattern.
- \(S\) be the additional incoming 16-bit value.
- \(L_n(x)\) denote the low \(n\) bits of \(x\).
- \(W(x)\) denote a 32-bit memory read at numerical address \(x\).

These are contract notation, not implementation identifiers.

Narrow stores retain the corresponding low-order bits under a fixed-width interpretation. Address arithmetic appears to use a 32-bit environment. Modulo-\(2^{32}\) interpretation of overflowing arithmetic and left shifts is an **inference**, not an established portable-language guarantee. Conclusions depending on that interpretation are conditional on it. Unsigned right shifts are logical.

### Entry calls and initial halfword trace

Four indirect calls precede the first direct store:

1. A call with displayed arguments \(2P\) and the extra incoming integer shifted left by four.
2. A call with no displayed arguments.
3. A call receiving \(2P\) in both displayed positions.
4. A call with no displayed arguments.

The first target depends on incoming control state; later targets are formed from embedded control-location values. Displayed argument lists do not establish complete dependency signatures.

The first four stores are 16-bit accesses:

| Order | Destination | Pattern |
|---|---:|---|
| 1 | \(2P\) | \(V\) |
| 2 | \(P\) | \(L_{16}(S\times32)\) |
| 3 | \(128P\) | \(V\) |
| 4 | \(64P\) | \(L_{16}(S\times32)\) |

With \(T=L_{16}(128P)\), three ordered pairs follow, each storing \(V\) at \(128P\), then \(T\) at \(64P\). Four more ordered pairs store zero at \(128P\), then \(T\) at \(64P\).

Thus \(128P\) receives four writes of \(V\), then four zero writes. The corresponding \(64P\) accesses comprise one shifted incoming-value write and seven writes of \(T\). Repeated stores remain separate events.

### Multiplier sampling and clearing

The multiplier global is read **three times before the first clearing store**, in this represented order:

| Sample | Use |
|---|---|
| \(G_1\), first read | Retained for the final four destinations. |
| \(G_2\), second read | Forms the second destination. |
| \(G_3\), third read | Forms the first destination. |

The six ordered 16-bit zero stores target:

\[
64G_3,\quad32G_2,\quad
1{,}048{,}576G_1,\quad524{,}288G_1,\quad
1{,}048{,}576G_1,\quad524{,}288G_1.
\]

No call intervenes between these three reads and the clearing stores. Nevertheless, a single sampled multiplier does not preserve the represented read structure. This distinction does not assert that the storage is volatile or externally changing.

A reset-associated global is then assigned zero. Additional zero assignments to that storage occur between subsequent call chains and after later halfword groups. Calls receive zero tuples, forwarded results, repeated results, and shifted results. A direct zero assignment does not establish the value after a later unresolved call.

### Call-derived halfword groups

The middle portion alternates call chains and groups of halfword stores. Represented 64-bit results supply low and high 32-bit components; selected high components shifted left by 16 become address-like quantities.

For such a quantity \(A\), destinations include:

- \(2A\) and \(A\).
- \(A+((A\mathbin{\&}0x00ffffff)\gg14)\).
- \(256A\).
- \(256A+B\), with \(B\) obtained from a later call.

These are numerical address formulas, not established structure fields.

Store groups distinguish zero payloads, halfwords retained from preceding groups, and newly narrowed shifted values. A retained halfword written before a new value is calculated cannot be replaced with that new value.

Under 32-bit bit-vector arithmetic, an address-like quantity formed by shifting left by 16 has zero low 16 bits. Narrowing it after another left shift by eight or ten therefore yields zero. Extraction before narrowing can differ: a masked right shift followed by a left shift of 15 may retain information in a halfword.

Later halfword groups use a narrowed call result at doubled destinations, clear associated destinations, and clear pairs scaled by \(2^{23}\) and \(2^{22}\). Neither the intended memory regions nor their independence is established.

### Explicit zero-address block

A subsequent section explicitly reduces its relevant address and payload quantities to zero. It then performs twelve separate 16-bit zero stores to numerical address zero:

- Two doubled-address/address pairs.
- One pair scaled by 256 and 128.
- One pair scaled by \(2^{27}\) and \(2^{26}\).
- Two further pairs scaled by 256 and 128.

No safe-buffer interpretation is established. These accesses must not be discarded as redundant.

Further groups clear twice a supplied address and the address itself. Their bases come from ordinary return values or additional post-call register state. Several pairs are repeated before another call.

### Byte-selected writes and word layouts

A recurring byte relationship reads an unsigned selector byte from a calculated address ending in offset one, then writes a byte at the selector’s numerical value plus 17. For these byte-derived selectors, the destination range is 17 through 272 inclusive.

Selector-read addresses vary. They include scaled call results, retained bases, earlier selectors scaled by two or four, and larger calculated quantities. The selector is not a full-width pointer loaded from memory.

Payloads include zero, narrowed shifted results, the low byte of a word read, and a retained word logically shifted right by 22. Calls separate many payload and clearing writes. A later explicit selector read must remain a fresh read, even when its address matches an earlier one.

Word stores commonly target a scaled quantity plus 20. Scales include 4, 8, 16, 512, and larger powers of two. Stored values include selectors, scaled results, retained snapshots, and other word reads. These formulas do not establish a common object type.

Some calculated blocks supply a word at offset zero and a payload word at offset four; an address twelve bytes beyond the block is passed to calls. There is also a byte write at a calculated base plus 28. No extent, ownership, or allocation is established for these regions.

### Auxiliary-global writes and retained samples

The auxiliary global has an ordered history distinct from the reset-associated assignments. Its initial direct assignment computes zero from an explicitly zero working quantity.

Much later, after numerous calls and writes, three separate reads occur. Define their retained results as \(A_1\), \(A_2\), and \(A_3\).

**First retained sample.** The first read occurs after a word store derived from a returned high component. \(A_1\) is retained across subsequent calls, then supplies the payload \(A_1\ll5\) for a 32-bit store at a newly returned value scaled by four, plus 20. That store uses the saved sample, not a reread.

**Second zero assignment and sample.** Later byte activity is followed by another direct zero assignment to the auxiliary global. A call chain then executes, followed by a zero word store at a returned value scaled by four, plus 20. Only then is \(A_2\) read.

After further calls, \(L_8(A_2)\) is written using the second reset-selector sample described below. The retained \(A_2\) also supplies:

- A call operand shifted left by two.
- A call operand logically shifted right by six.
- A later byte payload \(L_8(A_2\gg22)\).

Calls between the zero assignment and the read prevent concluding that \(A_2\) is zero.

**Independent destination sample.** After the third reset-selector sample has supplied a saved base, a word is read at 64 times that base. Call this word \(H\). The function stores \(H\) at \(4H+20\), then independently rereads the auxiliary global as \(A_3\). It retains the calculated destination contribution \(A_3\times2^{25}\) across another call chain and stores the retained \(H\) at:

\[
A_3\times2^{25}+20.
\]

Neither \(A_1\) nor \(A_2\) substitutes for \(A_3\). Calls and possible aliasing mean these samples are not necessarily equal or zero.

### Three reset-selector samples

The reset-selector global is read three separate times. Its storage width is not independently established; unlike an explicit byte load, its value is not proven to lie between 0 and 255.

| Sample | Established uses |
|---|---|
| \(R_1\), first read | Byte clear at \(R_1+17\); retained operands in subsequent calls, including repeated \(R_1\) and \(R_1\ll2\); later byte-selector read at \(2R_1+1\). |
| \(R_2\), later read | Destination \(R_2+17\) for \(L_8(A_2)\), after the auxiliary sample has been retained across calls. |
| \(R_3\), read after further calls | Destination \(R_3+17\) for \(L_8(A_2\gg22)\); saved base for a later word read at \(64R_3\). |

After the \(R_3\)-selected byte write, another call chain runs before the word read at \(64R_3\). That read uses the saved third sample, not the then-current global value. Its result is \(H\) in the auxiliary-global sequence above.

These are independent sampling points, not evidence of a stable global address. The record does not establish whether this global overlaps reset-associated or other global storage.

### Address-68 sampling and nearby field changes

Four distinct word-read events must be preserved.

The first two read the fixed numerical address 68 as arguments to separate calls:

1. A calculated base’s byte at offset 17 is assigned 8.
2. The first word read at numerical address 68 supplies an argument to a call.
3. Further calls execute.
4. The same calculated byte field is assigned 5.
5. The second word read at numerical address 68 supplies an argument to a different call.

The second call does not use a cached first sample. Intervening calls and the byte update separate the reads.

Much later, after additional call chains and auxiliary-global activity:

3. A third word read at numerical address 68 supplies the payload of a word store at \(8U+20\), where \(U\) is a fresh call result.
4. After another call chain, a word read at \(D+68\) supplies a different word-store payload, where
   \[
   D=(U\mathbin{\&}0x3fffffff)\gg20.
   \]

The fourth read uses a retained calculation from \(U\), not a substituted fixed-address sample. \(D\) ranges from 0 to 1023 under the represented unsigned interpretation. If \(D=0\), the fourth read also addresses 68, but remains a separate event.

### Other late state changes

Two calculated bases each receive equal byte payloads at offsets 17 and 1, in that order. Other late word stores copy retained scaled results into separately calculated destinations.

One call result is logically shifted right by 18 and assigned to a supervisor-associated global. Subsequent calls consume the retained shifted result. A later result is independently shifted right by 18; equality between these computations is not established.

Additional selector reads use numerical address one. Some selected writes clear bytes; another retained selector becomes a word-store payload through an address derived from post-call state.

### Terminal loop

Before the loop, the relevant selector-location base is explicitly zero. A byte is read at numerical address one. A call result shifted left by two supplies a 32-bit payload, whose low byte is written at the sampled selector plus 17.

The unconditional loop alternates two five-call chains:

- The first begins with the current shifted-result operand and the previously sampled selector shifted left by 18.
- After that chain, address one is read again. A byte extracted from a retained quantity by logical right shift of 22 is written at the newly sampled selector plus 17.
- The second chain begins with a fresh result shifted left by two and ultimately supplies the next iteration’s first operand.

The extraction quantity initially retains the pre-loop payload. At the end of the first iteration it is explicitly set to zero, and remains zero thereafter in the visible loop. Thus the first extraction write may be nonzero; subsequent extraction writes are zero. Destinations and call arguments remain selector-dependent.

There is no visible exit condition, iteration bound, or normal return.

## Side effects

Direct effects include ordered byte, halfword, and word accesses; repeated global zero assignments; a supervisor-associated global update; and an unbounded sequence of indirect calls if execution continues.

Retained samples remain distinct from later reads of the same storage. This applies to the multiplier, auxiliary global, reset-selector global, selectors in memory, and fixed address 68.

No atomicity, idempotence, reentrancy, concurrency safety, or preservation across calls is established. Calculated writes may alias globals or later read locations.

No explicit validation, error branch, rollback, or recovery is visible. A fault or nonreturning dependency may leave only a prefix of the effects completed.

## Dependencies

The supplied identity map identifies only F-363fc3dbed11. No other opaque function ID is established. All indirect dependencies therefore remain **documented_only unresolved dependencies**; assigning invented function identities would add unsupported information.

Established interactions include zero-valued arguments, forwarded results, shifted operands, split 64-bit results, additional post-call state, and calls with no displayed arguments.

Dependency signatures, ownership behavior, global preservation, errors, blocking, and target equivalence are unknown. Similar call expressions do not prove identical callees.

## Acceptance examples

These are conditional static criteria, not executed tests.

- **Initial trace:** With valid destinations and returning calls, the initial halfword stores follow the specified order. Replacing repeated stores with final values is not trace-equivalent.
- **Multiplier sampling:** If all three reads yield \(g\), the destinations simplify numerically to the six multiples of \(g\), but three reads remain represented. If a supported environment supplies \(a,b,c\), the first two stores use \(64c\) and \(32b\); the final four use \(a\).
- **Auxiliary retention:** If the first auxiliary sample is 3 and a later call changes that global, the saved-sample word payload remains 96 under the stated arithmetic model.
- **Independent auxiliary destination:** If \(A_3=1\), the corresponding retained-\(H\) store targets numerical address 33,554,452. Neither earlier auxiliary sample selects that destination.
- **Reset-selector progression:** If \(R_2=40\) and \(R_3=80\), the auxiliary-derived byte writes target 57 and 97. The later word read uses address 5,120 even if a call subsequently changes the global.
- **Address-68 mutation:** If the first two fixed-address reads obtain different words, their separate calls receive their respective samples. The later fixed-address store payload is a third sample.
- **Calculated address-68 read:** If \(D=0\), the fourth read also uses address 68, without becoming equivalent to any earlier read.
- **Byte-selector boundary:** An explicit selector byte of 255 selects destination 272. This bound does not automatically apply to reset-selector global samples.
- **Zero-address stores:** If all twelve stores complete, all twelve occur. If an earlier store faults, later effects are not required.
- **Loop progression:** Returning calls and successful accesses imply continued looping. The first extraction payload may be nonzero; subsequent extraction payloads are zero.
- **Interrupted progression:** A nonreturning call prevents any obligation for subsequent direct effects. Earlier stores are not rolled back.

## Uncertainties

The following remain **documented_only**:

- Application purpose, intended callers, and complete entry convention.
- Exact machine semantics for signed shifts, overflow, and pointer conversion.
- Endianness, alignment, memory mapping, and low-address validity.
- Exact global widths, overlaps, and alias relationships.
- Indirect-target identities and complete dependency contracts.
- Whether calls modify globals, selectors, payload locations, or mappings.
- Behavior in omitted regions and external mechanisms that may redirect execution.

Hardware programming is inferred intent only. Global stability, zero-valued later samples, and dependency memory ownership are not inferred.

## Evidence

The contract is based solely on static inspection of the supplied representation, independently of the prior draft’s claims.

Direct static evidence supports the three multiplier reads, auxiliary-global writes and retained snapshots, three reset-selector reads, four address-68-related word reads, access widths, repeated stores, call-result dataflow, and unconditional terminal loop.

The supplied annotations report removed unreachable regions and overlapping global symbols. They limit conclusions about omitted executable behavior and storage independence; they do not establish runtime effects.

No dependency implementation inspection, runtime execution, smoke run, or runtime tests have been performed. Acceptance examples express conditional obligations, not measured results.
