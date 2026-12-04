<!-- Trusted provenance: F-55abad9cb649; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-55abad9cb649

## Purpose

F-55abad9cb649 performs an ordered sequence of indirect calls, narrow memory writes, word accesses, and global assignments, then enters an unconditional repeating call-and-byte-write sequence. The supplied static representation contains no reachable normal return.

**Established static evidence:** the function uses numeric address scaling, 8-bit selector reads, 16-bit stores, 32-bit reads and stores, retained call results, repeated global observations, and an unbounded terminal loop.

**Inferred intent:** portions resemble initialization or low-level state manipulation. No application-level service, hardware protocol, reset operation, exception handling, or interrupt behavior is established.

This contract describes the supplied representation. It does not establish that the represented control flow, recovered arithmetic types, implicit inputs, or indirect-call interfaces accurately describe machine execution.

## Interface

### Explicit inputs

| Input | Represented width | Role |
|---|---:|---|
| First argument | 32 bits | No explicit use in the visible body. |
| Second argument | 32 bits | No explicit use in the visible body. |
| Third argument | Pointer used through 32-bit numeric conversions | Supplies an initial halfword destination and seeds scaled numeric addresses. |
| Fourth argument | 16 bits | Supplies initial halfword-store data. |

The third argument is not established as an array pointer. Multiplying its numeric value by 2, 64, or 128 scales an address; it does not establish an array access at a corresponding element offset.

No explicit read of the halfword initially stored at the third argument precedes its overwrite. The absence of visible uses of the first two arguments does not establish their irrelevance to the complete machine interface.

### Additional entry state

Execution also depends on:

- An incoming execution-context value used to determine the first indirect target.
- An implicit 32-bit input shifted left by four for that call.
- An implicit signed 16-bit input shifted left by five for early stores.
- Ordinary, paired-word, and secondary-register results from calls.
- Global storage and dynamically addressed memory.

The four explicit arguments do not completely determine an invocation.

### Outputs and preconditions

There is no represented return value, success indicator, or structured error result. Observable outputs are memory effects and dependency interactions.

Progress requires executable reached call targets, returning dependencies, and accessible memory supporting each reached access width and direction. Alignment restrictions must also be satisfied. The function does not visibly check these conditions. A non-null third argument alone is insufficient; execution includes low numeric addresses and address zero.

No direct allocation, release, reference counting, or ownership transfer is identified. Writing through an address does not establish ownership. Dependency ownership and lifetime effects remain unknown.

## Behavior

### Arithmetic and observation model

Explicit memory widths are 8, 16, and 32 bits. Address intermediates are represented as 32 bits. Some call results are represented as 64 bits and consumed as separate low and high 32-bit portions; this does not establish a native 64-bit return convention.

Narrow stores retain the low bits appropriate to their width. Unsigned right shifts are logical. Where this contract describes wrapping address arithmetic, that description is conditional on a 32-bit machine-arithmetic interpretation: results are reduced modulo \(2^{32}\). Signed overflowing multiplication and signed left shifts remain **documented_only** where recovered types prevent a stronger conclusion.

Repeated reads and writes are separate observable events, even when their addresses or values coincide. Calls are observation boundaries: globals and memory must not be assumed unchanged across them. Internal ordering of independent reads within one expression is not independently established.

The following descriptive global labels identify roles, not allocation boundaries:

| Label | Visible role |
|---|---|
| Seed region | Read three times for early halfword destinations. |
| Region A | Receives five explicit zero assignments. |
| Region B | Receives two explicit zero assignments and is read three times. |
| Destination region | Read three times for destination-related calculations. |
| Region C | Receives a reduced unsigned call result. |

Their declaration widths are incompletely supplied. They are not established to be disjoint from one another or from derived accesses.

### Entry calls and initial halfword writes

Four indirect calls precede the first direct store. The first receives twice the numeric third-argument address and the implicit 32-bit entry input shifted left by four. The third receives twice the third-argument address in both visible argument positions. The second and fourth have no explicit arguments in the representation.

Let \(P\) be the numeric third-argument address, \(V\) the fourth argument, and \(H\) the low 16 bits of the implicit signed halfword input multiplied by 32, subject to the arithmetic qualification above.

The next 18 halfword stores have no intervening calls:

| Group | Ordered stores |
|---|---|
| Initial pair | \(V\) at \(2P\), then \(H\) at \(P\). |
| First scaled pair | \(V\) at \(128P\), then \(H\) at \(64P\). |
| Next three pairs | Each writes \(V\) at \(128P\), then the low 16 bits of \(128P\) at \(64P\). |
| Final four pairs | Each writes zero at \(128P\), then the low 16 bits of \(128P\) at \(64P\). |

### Seed observations

The seed region is read three separate times before any of the following six stores. Let those observations, in order, be \(S_1\), \(S_2\), and \(S_3\).

The six zero-valued halfword stores target, in order:

1. \(64S_3\).
2. \(32S_2\).
3. \(2^{20}S_1\).
4. \(2^{19}S_1\).
5. \(2^{20}S_1\).
6. \(2^{19}S_1\).

The first observation supplies the final four destinations. The second supplies the second destination, and the third supplies the first destination.

No intervening call occurs, but equality of these observations still requires an additional stability assumption. The supplied representation does not establish immutable storage, absence of external modification, or side-effect-free reads. Later stores do not refresh already captured seeds, even if they overlap the seed region.

### Region A assignment boundaries

Region A receives five distinct zero assignments:

| Assignment | Position |
|---|---|
| First | After the six seed-derived stores. Four calls follow: four explicit zero arguments, no explicit arguments, two zero arguments, then no explicit arguments. |
| Second | After those four calls. Eight further calls propagate results and shifted results. |
| Third | After those eight calls, before the long paired-result and call-dependent halfword-update region. |
| Fourth | After that region’s final scaled halfword stores. Fourteen calls follow, using arguments derived from explicitly zeroed retained values. |
| Fifth | After those fourteen calls and twelve zero-valued halfword stores whose represented destinations are all address zero. |

These assignments do not establish that Region A stays zero between boundaries. Calls, aliases, or other memory effects may change its bytes.

### Call-dependent halfword updates

Between Region A’s third and fourth assignments, call results provide address seeds and stored data. Visible access forms include:

- Addresses formed from a high 32-bit result portion shifted left by 16.
- Halfword writes at a seed, twice that seed, and the seed plus a masked displacement.
- Halfword writes at 256 times a seed, with some destinations additionally offset by a call result.
- Later writes through a reduced low-address portion of a seed and through scales of its upper half.

For an unsigned 32-bit seed \(T\), the displacement \((T \mathbin{\&} 0xffffff) \mathbin{\gg} 14\) is a byte displacement in 0–1023. When \(T\) was formed by a 32-bit left shift of 16, this displacement is a multiple of four in 0–1020.

Some expressions necessarily truncate to zero under the 32-bit interpretation. Their writes remain memory events and must not be removed from the behavioral account.

After Region A’s fifth assignment, a direct call-result address receives zero halfwords at its numeric double and at the address itself. Four later secondary-register-derived addresses supply additional zero-halfword destinations. For each of the first three, the double-address/base-address pair occurs twice; for the fourth it occurs once. Region B’s initial assignment follows the final pair.

### Selector-byte writes and local layouts

A large middle region alternates indirect calls with byte and word accesses. A recurring operation reads an unsigned selector byte and writes a byte at the selector’s numeric value plus 17. These destinations range from address 17 through address 272.

This is not a pointer-table lookup: the selector is one byte. Other writes use direct global-derived, call-derived, or word-derived addresses and are not selector-bounded.

Stored bytes include zero, low bits of shifted call results, low bytes of loaded words, and upper bits selected from retained unsigned values. Selector sources are frequently reread after calls. A retained selector and a fresh read of its former source are not interchangeable.

Word writes commonly target scaled numeric bases plus 20 bytes. Scales include 4, 8, 16, 512, and larger powers of two. Stored values include zero, retained results, shifted global snapshots, loaded words, and address-related quantities.

Two later record-like sequences read 32-bit words at offsets 0 and 4 from derived bases and pass the corresponding address at offset 12 to calls. Only these offsets are established; no object type, allocation size, or ownership relation follows.

Other direct byte stores use offsets 1, 17, and 28. One retained base receives byte value 8 at offset 17, then byte value 5 at the same offset after intervening calls.

### Region B: assignments and retained observations

Region B’s chronology is:

1. **Initial zero assignment:** immediately after the secondary-register-derived halfword stores.
2. **First read:** after a later paired-result-derived word store. Seven calls intervene before this retained snapshot, shifted left by five, is written as a word at a call-derived address plus 20.
3. **Second zero assignment:** much later, after the second record-like sequence and subsequent calls.
4. **Second read:** five calls and a zero-valued word store follow that assignment, then Region B is read afresh. Five more calls precede writing this snapshot’s low byte through the second destination-region observation. The snapshot also supplies shifted call arguments and a later byte derived by shifting right by 22.
5. **Third read:** after further calls, the third destination-region observation, a scaled word load, and a word store of that loaded value. This fresh Region B observation is multiplied by \(2^{25}\) and retained. Five calls intervene before the previously loaded word is stored at this scaled address plus 20.

Neither later read may be replaced with an earlier zero assignment or snapshot. The global can change across the intervening calls or overlapping accesses.

### Destination-region observations

The destination region is read three times:

| Observation | Immediate effect | Later retained use |
|---|---|---|
| First | Converted to a 32-bit numeric value; zero byte written at that value plus 17. | Passed into calls, shifted left by two for another call, and used to read a selector at twice the retained value plus 1. |
| Second | Supplies the destination, at offset 17, for the low byte of Region B’s second snapshot. | No separately retained destination snapshot is visible here. |
| Third | Converted to 32 bits; receives the byte derived from Region B’s second snapshot shifted right by 22, at offset 17. | After five calls, supplies the address of a word load at 64 times this retained value. |

The word loaded through the third observation is stored at four times its own numeric value plus 20. It is also retained across calls for the later Region B-derived destination.

The underlying global width and the precise conversion in the second observation remain incompletely declared. None of these three observations is established to equal another.

### Fixed-low-address word reads and reduced-index provenance

There are three distinct fixed-address word reads at \(0x44\):

- **First:** after a retained-base word has been loaded and shifted left by ten, and after byte value 8 has been written at that base plus 17. This word supplies the middle argument of the next three-argument call.
- **Second:** after that call and four further calls, byte value 5 is written at the same base plus 17. A fresh word read at \(0x44\) supplies an argument of the next call.
- **Third:** much later, after the later Region B and destination-region activity. A newly returned unsigned 32-bit call result supplies the destination scale for storing this fresh word.

For the third event, distinguish three values:

| Value | Provenance and use |
|---|---|
| \(R\) | Newly returned unsigned 32-bit call result. Determines the word-store destination \(8R+20\). |
| \(Q\) | Word read at fixed address \(0x44\). Supplies the data stored at \(8R+20\). |
| \(I\) | Reduced index \((R \mathbin{\&} 0x3fffffff) \mathbin{\gg} 20\). Retained for a later computed-address read. |

**The index comes from \(R\), not from \(Q\).** The word loaded by the third fixed-address read does not determine this index.

Five calls follow before a separate word read at \(0x44+I\). That read’s value is stored at a call-derived address plus 20.

The index range is 0–1023, so the computed read’s starting address ranges from \(0x44\) through \(0x443\), inclusive. It need not be word-aligned. If \(I=0\), the computed address equals \(0x44\), but the later read remains a distinct observation and need not return \(Q\).

### Reduced global result and terminal repetition

Near the end, an unsigned call result shifted right by 18 is assigned to Region C. The retained reduced value is in 0–16383. Its subsequent right shift by 19 therefore produces zero. Later calculations use the retained value, not a fresh Region C read.

Further calls, selector accesses, and word stores precede the terminal loop.

Immediately before the loop, an explicitly zeroed retained index selects a byte read at address 1. A call result shifted left by two supplies the byte written at that selector plus 17. Let \(W\) denote this retained unsigned 32-bit shifted result.

Each iteration contains:

- Five indirect calls, starting with the current shifted result and the preceding selector shifted left by 18.
- A fresh selector-byte read at address 1.
- A byte write at that fresh selector plus 17.
- Five further indirect calls.
- A new shifted result for the next iteration’s arguments.

The first in-loop write stores the low eight bits of \(W \mathbin{\gg} 22\). The separately retained data source is then set to zero, so subsequent in-loop writes store zero. New call results continue to influence call arguments but do not replenish that byte-data source.

There is no visible exit condition, iteration bound, normal return, or local cancellation mechanism.

## Side effects

Direct effects include the ordered byte, halfword, and word accesses; the global assignments and observations above; and an unbounded sequence of indirect calls.

No rollback, restoration, validation, retry, recovery, or structured error-reporting path is visible. A fault or nonreturning dependency may stop progress after earlier effects have occurred.

Global overlap may couple otherwise separately labeled regions. Atomicity, concurrency safety, reentrancy, interrupt safety, and device-memory ordering are not established.

## Dependencies

The supplied dependency map identifies only F-55abad9cb649. No opaque function IDs are provided for the indirect dependencies; their identities and individual contracts remain **documented_only**.

Dependencies supply ordinary results, apparent paired-word results, and secondary-register outputs. Their external effects are unknown. No dependency is assumed to preserve globals, preserve selector memory, return normally, or allocate or release memory.

Calls with no explicit arguments are not established as parameterless at machine level. Similar call shapes do not establish identical targets.

## Acceptance examples

These are conditional static acceptance criteria, not executed tests. Each assumes the relevant calls return, accesses succeed, and the stated arithmetic interpretation applies.

1. **Initial write order.** With \(P=0x1000\), \(V=0xABCD\), and implicit halfword input 3, the first stores write \(0xABCD\) at \(0x2000\), then \(0x0060\) at \(0x1000\). Subsequent scaled pairs target \(0x80000\) and \(0x40000\).

2. **Independent seed observations.** If the seed reads yield 1, 2, and 3, the zero-halfword destinations are \(0xC0\), \(0x40\), \(0x100000\), \(0x80000\), \(0x100000\), and \(0x80000\), in that order.

3. **Snapshot retention.** If Region B’s first read yields 3 and an intervening call changes the global to 9, the later snapshot-derived word is 96, not 288.

4. **Fresh destination observations.** If the second destination observation is 2 and the third is 7, their byte destinations are 19 and 24. The later scaled word load starts at 448, even if a subsequent call changes the global.

5. **Call-result index, independent read data.** If \(R=0x00400000\) and the third fixed-address read returns \(Q=30\), the function stores 30 at \(0x02000014\). The retained index is 4, so the later computed-address read starts at \(0x48\). A different \(Q\) changes that stored word, not this index.

6. **Coincident addresses, separate reads.** If \(R=0\), the third fixed-address word is stored at address 20 and \(I=0\). The later computed read again starts at \(0x44\), but may observe a different word after the intervening calls.

7. **Selector interpretation.** A selector of \(0xF0\) selects byte destination \(0x101\). A fresh selector of 7 after an earlier selector of 2 selects 24 rather than 19.

8. **Truncation and loop transition.** An implicit halfword input \(0x1000\), multiplied by 32, has zero low halfword. Separately, terminal \(W=0x00400000\) supplies first in-loop byte 1; subsequent in-loop writes supply zero.

9. **Progress and failure.** Successful progress reaches the unconditional terminal repetition, not a normal return. An earlier fault or nonreturning dependency has no visible rollback mechanism.

## Uncertainties

The following remain **documented_only**:

- Complete ABI, implicit inputs, and secondary-result conventions.
- Indirect dependency identities, behavior, and ownership effects.
- Global declaration widths, overlap, and access properties.
- Exact signed-overflow and signed-shift machine semantics.
- Endianness, alignment tolerance, and low-address mappings.
- Ordinary-memory versus device-memory interpretation.
- Internal ordering of independent reads within individual expressions.
- Accuracy and completeness of represented control flow.
- Application-level intent and actual runtime reachability.

No runtime tests have been performed.

## Evidence

Established evidence is limited to the supplied static representation: explicit access widths, arithmetic dependencies, ordered call expressions, three seed observations before six stores, five Region A assignments, two Region B assignments and three observations, three destination-region observations, and unconditional terminal repetition.

For the corrected low-address provenance, the representation separately establishes a returned unsigned value, a fixed-address word supplying store data, reduction of the returned value to an index, and a later read using that retained index. The fixed-address word does not feed the index calculation.

The supplied material also reports removed control-flow regions and overlapping global symbols. These reports limit confidence; they do not independently establish machine behavior. No dependency validation or runtime observation supports stronger claims.
