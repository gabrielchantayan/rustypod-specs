<!-- Trusted provenance: F-773ee5afb26d; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-773ee5afb26d

## Purpose

F-773ee5afb26d performs an ordered sequence of indirect calls, calculated-address memory accesses, and shared-state updates. If dependencies return and accesses permit continuation, execution reaches an unconditional loop containing further calls, routing-byte reads, and byte stores. No normal return is represented.

**Established static evidence:** direct accesses include 8-bit byte, 16-bit halfword, and 32-bit word operations. Addresses depend on explicit arguments, ambient entry state, dependency-result channels, shared globals, and memory contents. Repeated reads and equal-valued stores remain separate represented operations.

**Inferred intent:** clearing sequences and repeated paired writes might implement initialization or device programming. Neither interpretation establishes an application-level purpose, device identity, or success condition. Annotations and symbolic names do not establish privileged-operation semantics.

This contract describes the supplied static representation. It does not recast the routine as a bounded buffer initializer or assume that apparently redundant effects are dispensable.

## Interface

### Explicit inputs

| Argument position | Represented width or form | Established use |
|---|---|---|
| First | Opaque 32-bit quantity | No explicit consumption is visible. |
| Second | Opaque 32-bit quantity | No explicit consumption is visible. |
| Third | Address of a signed 16-bit quantity | Supplies a direct halfword destination, numerical address seeds, and call arguments. |
| Fourth | Opaque 16-bit quantity | Supplies several initial halfword values. |

The third argument supplies no allocation extent or length. Multiplying its numerical address by two, 64, or 128 produces an absolute calculated address, not an element offset within an established array.

Additional entry requirements include an entry-associated code-location value, an ambient 32-bit quantity used after a four-bit left shift, and an ambient signed 16-bit quantity used after a five-bit left shift. Later execution consumes ordinary dependency results, low and high components of represented 64-bit results, and secondary machine-result channels.

Explicit arguments alone therefore do not determine execution.

### Results, errors, and ownership

There is no explicit return value or represented normal completion path. Continuing execution ends in indefinite repetition.

No visible branch interprets a dependency result as an error, checks a calculated address, implements rollback, or imposes a timeout. Nonreturning dependencies and access or execution faults can prevent subsequent effects. Fault delivery and handling are **documented_only**.

No allocation, release, ownership transfer, or retention agreement is established. Passing an address to a dependency does not establish that the dependency owns, preserves, or releases the referenced storage.

### Widths and preconditions

The represented address calculations use 32-bit quantities. Multiplication, addition, and left shifts are described by their low 32-bit machine result. Byte and halfword stores retain the low eight and 16 bits. Explicit unsigned right shifts insert zeros.

This arithmetic description is not a portable-language guarantee for signed overflow or signed left shifts. Byte order, alignment requirements, and access-fault behavior are **documented_only**.

Continuation requires executable indirect targets, meaningful entry and result channels, and permitted accesses at every calculated width. No null, bounds, alignment, or overflow guards are visible. A zero address is not treated as a no-op.

## Behavior

### Entry and initial halfword writes

Four indirect calls precede the first direct store:

1. F-D001 receives twice the third argument’s numerical address and the ambient 32-bit quantity shifted left by four.
2. An unresolved dependency receives no explicit arguments.
3. Another unresolved call receives twice the third argument’s address in both visible argument positions.
4. Another unresolved call receives no explicit arguments.

After these calls, the routine writes the fourth argument as a halfword at twice the third argument’s address. It then writes the low 16 bits of the ambient signed quantity shifted left by five at the original address.

Eight ordered halfword pairs follow without an intervening visible call:

| Pairs | First write, at 128 times the third argument’s address | Second write, at 64 times that address |
|---|---|---|
| 1 | Fourth argument | Ambient signed quantity shifted left by five, narrowed to 16 bits |
| 2–4 | Fourth argument | Third argument’s address shifted left by seven, narrowed to 16 bits |
| 5–8 | Zero | The same narrowed address-derived value |

Each row describes separate stores for every indicated pair. Aliasing and equal values do not collapse the sequence.

### Initial global-seed clearing

Designate the initial shared address seed **G-S**. Three represented observations precede six zero-halfword stores:

- The first observation is retained for four large-scale destinations.
- The second determines the destination scaled by 32.
- The third determines the destination scaled by 64.

The store order is:

| Store | Destination |
|---|---|
| 1 | 64 times the third G-S observation |
| 2 | 32 times the second observation |
| 3 | 1,048,576 times the first observation |
| 4 | 524,288 times the first observation |
| 5 | 1,048,576 times the first observation |
| 6 | 524,288 times the first observation |

All three observations precede these stores. A store overlapping G-S cannot retroactively change a retained destination basis. No visible dependency call intervenes, but this does not establish atomicity, synchronization, or exclusion of external mutation.

The three occurrences are distinct represented reads. Whether they correspond to separately observable physical loads is **documented_only**.

A separate global, **G-A**, is then explicitly cleared.

### Call-mediated halfword regions

Subsequent chains include calls receiving four zeros, forwarding earlier results, and receiving shifted results. Further explicit clears of G-A occur at later boundaries. A clear is an event, not an invariant that dependencies or aliased stores preserve.

An extensive halfword region derives bases from high 32-bit components of represented 64-bit results, frequently by shifting them left by 16. Recurring destinations include twice a base, the base itself, and the base plus an unsigned displacement obtained by retaining its low 24 bits and shifting right by 14.

Some groups write, in order:

- Twice the base.
- The masked-displacement destination.
- Twice the base again.
- The base itself.

Other groups write their first two destinations, cross further dependency calls, and then write a dependency-provided displacement plus 256 times the base, followed by 256 times the base. The displacement-producing calls separate observable effects and cannot be removed by grouping all stores together.

Values include explicit zeros, retained halfwords, narrowed shifts, a masked-and-shifted extraction, and a narrowed dependency result. The extraction that retains 30 bits, shifts right by 20, and then shifts left by 15 can produce a nonzero halfword.

Conversely, a 32-bit base formed solely by a left shift of 16 has zero low 16 bits. Narrowing that base, or that base shifted further left by eight or ten, produces zero. This fact simplifies stored values, not the existence of stores.

Later writes use a smaller base obtained from the low 24 bits of an earlier base shifted right by eight. They also write a narrowed dependency result at twice a retained base and zero at the base. Another sequence alternates zero halfwords at 8,388,608 and 4,194,304 times the retained base’s unsigned upper half, with two repetitions.

### Explicit zero-address and secondary-result writes

A subsequent region explicitly zeros its retained arithmetic inputs and passes zero-valued arguments through several calls. Twelve ensuing halfword stores reduce to numerical address zero and zero stored values.

These stores are unconditional within the reached region. No implicit allocation, redirection, or null-address suppression is established.

After another call chain, an ordinary result supplies a halfword-address basis. A zero halfword is written at twice that address, then at the address itself.

Four later groups use secondary machine-result channels:

- Each of the first three groups repeats the doubled-address/original-address zero pair twice.
- The fourth performs one pair.

The actual calling convention providing these channels is **documented_only**.

### Routing bytes and word updates

A global designated **G-B** is explicitly cleared at the transition to the byte/word region. Calls then supply a result used for a zero word store at four times that result plus 20.

A recurring routing operation reads an unsigned byte, zero-extends it, and uses its numerical value plus 17 as a byte destination. These destinations range from numerical address 17 through 272. No hidden table origin is established.

Routing sources include scaled retained addresses plus one, twice or four times an earlier routing value plus one, and addresses derived from dependency results or memory contents. Repeating a source expression after intervening calls represents a fresh read, not reuse of the earlier byte.

Stored bytes include zeros, low bytes of results shifted left by two or three, low bytes of word reads, and unsigned upper-bit selections. Some destinations instead use a full-width retained base plus 17. Some pairs write the same byte first at base plus 17 and then at base plus one. Another store targets four times a result plus 28.

The routine writes eight and later five to the same retained base-plus-17 destination, with calls between them. The earlier write remains part of the behavior.

Word destinations frequently have the form four times a result plus 20. Other calculations use factors of eight, 16, 512, 4,096, and 33,554,432. Values include routing bytes, zero, scaled addresses, global observations, memory contents, and dependency results.

Word reads at offsets zero and four, and addresses advanced by 12 bytes, establish limited local relationships. Offsets one, four, 12, 17, 20, and 28 do not establish a uniform object layout across the routine.

When a routing read and a word-value read feed one represented assignment, their finer physical read order is **documented_only** unless separately established by the representation.

### Three distinct later G-B observations

The later uses of G-B require three separately identified observations. The initial clear and later clear do not determine their values.

**First observation: retained word value.** After a result-derived word store, the routine reads G-B and retains that observation across a dependency chain. It later writes a word containing that retained value shifted left by five, at four times a newly obtained result plus 20. Changes to G-B after this observation do not change the retained source value.

**Second observation: retained byte values after the later clear.** Farther on, the routine clears G-B again. Five calls follow, then a zero word store at four times a result plus 20. Only after that store does the routine read G-B again.

This second observation is retained across subsequent calls and supplies two byte values:

- Its low byte is stored at a destination obtained from a reading of **G-C**, plus 17.
- After more calls, the low byte of the retained observation unsigned-shifted right by 22 is stored at a destination obtained from another G-C reading, plus 17.

The G-C readings are separate; their destinations need not match. The second G-B observation is not replaced by the preceding explicit zero assignment, because intervening calls and the word store may affect shared state.

**Third observation: retained word destination.** After the second byte write and further calls, the routine reads a word at 64 times the retained later G-C observation. It retains that word value and writes it at four times its own numerical value plus 20.

Only after this word read and word store does the routine freshly read G-B a third time. This third observation supplies an address basis: its low-32-bit product with 33,554,432. A five-call chain then occurs. The subsequent word store targets that retained product plus 20 and writes the previously retained word value.

Thus:

- The third observation is address-producing, not another use of the second observation’s retained byte source.
- Neither prior clear determines this destination.
- The preceding calculated word store may alias G-B and affect the fresh observation.
- Changes to G-B during the following call chain do not change the already retained destination basis.

Under the 32-bit arithmetic model, multiplication by 33,554,432 depends only on the observation’s low seven bits. This arithmetic consequence does not eliminate the fresh read.

### Fixed addresses and later state

The routine reads a word at numerical address 68 on multiple occasions. Another operation reads at a retained calculated displacement plus 68. These observations need not agree.

A later unsigned 32-bit result is shifted right by 18 and assigned to **G-D**. Its value is therefore between zero and 16,383. A subsequent unsigned right shift of that retained reduced value by 19 produces zero.

A separate dependency result is independently shifted right by 18. It is not the observation assigned to G-D; its own later right shift by 19 also produces zero.

Further stores use secondary-result destinations and retained routing data. Additional call-mediated word updates precede the terminal region.

### Terminal repetition

Before the loop, the routing selector is explicitly zero. The routine reads an unsigned byte at selector times 32 plus one, therefore numerical address one, and writes the low byte of a result shifted left by two at the routing byte’s value plus 17.

Each iteration contains two ordered groups of five calls:

- The first begins with the retained shifted result and the preceding routing byte shifted left by 18.
- After those calls, the routine rereads the unsigned byte at address one and performs a byte store at its value plus 17.
- The second call group begins with a newly obtained result shifted left by two.
- Its final result determines the retained shifted argument for the next iteration.

The first in-loop byte value is the low byte of the initially retained shifted result unsigned-shifted right by 22. At the first iteration’s end, the retained source for this particular byte value becomes zero. Every subsequent in-loop byte store therefore writes zero.

The routing byte remains freshly read each iteration, so destinations may change. No loop exit or normal return is visible.

## Side effects

Direct effects include calculated-address stores at three widths, routing-byte and word reads, global updates, and indirect calls.

Shared-state observations include three initial G-S reads and three later G-B reads with distinct roles: shifted word value, retained byte values, and retained word destination. G-C supplies separately observed address bases. G-D receives a reduced dependency result.

Aliasing may connect destinations, globals, and future read sources. No disjointness guarantee is supplied. In particular, a write before the third G-B observation may change that observation, whereas later writes cannot retroactively change the retained destination.

No synchronization, barrier, reentrancy guard, or rollback is visible. Final memory contents alone do not characterize the ordered effects. Dependency-internal effects, including memory-management effects, remain unknown.

## Dependencies

| Opaque function ID | Role | Established interaction |
|---|---|---|
| F-D001 | Entry-derived indirect target | Receives two calculated 32-bit arguments before any direct store. |
| F-D002 | Unresolved indirect-target family | Receives zero, retained, shifted, address-like, memory-derived, and result-derived arguments throughout execution. |

F-D002 groups unresolved roles; it does not assert that all such calls reach one function.

Consumed outputs include 32-bit results, low/high components of represented 64-bit results, and secondary machine-result channels. No supplied dependency contract establishes global preservation, memory preservation, ownership, purity, error meanings, or guaranteed return.

No visible status branch prevents zero or negative-looking results from entering subsequent arithmetic and accesses.

## Acceptance examples

These are conditional static consequences, not executed tests. Each requires preceding operations to reach the relevant region and accesses and calls to permit continuation.

1. **Seed read/store order.** If the three G-S observations are one, two, and three, clearing destinations are 192; 64; 1,048,576; 524,288; 1,048,576; and 524,288. Each receives a zero halfword.

2. **Seed aliasing.** A clearing store overlapping G-S does not change destinations already derived from its three preceding observations.

3. **Narrowing.** A base formed by a 32-bit left shift of 16, then shifted left by eight and narrowed to a halfword, yields zero without removing the store.

4. **Unsigned routing.** A routing byte of 255 selects numerical destination 272, not a signed-negative destination.

5. **Three independent G-B uses.** Suppose the first later G-B observation is one, the second is hexadecimal 00400041, and the third is three. The first supplies word value 32. The second supplies byte values 65 and one. The third supplies word destination 100,663,316. No equality among these observations is required.

6. **Destination retention.** If the third G-B observation is three and a subsequent dependency changes G-B to seven, the pending word destination remains 100,663,316. Its value remains the earlier retained word, not a new G-B reading.

7. **Fresh address observation.** A second G-B observation of zero does not force the later word destination to 20. If the third observation is one, that destination is 33,554,452.

8. **Address-product width.** Third G-B observations of one and 129 produce the same destination, 33,554,452, under low-32-bit multiplication. They remain separate possible observations.

9. **Explicit zero address.** The twelve zero-derived halfword stores target numerical address zero; continuation requires those accesses to be permitted.

10. **Terminal destinations.** Successive routing bytes of three and seven select destinations 20 and 24. From the second loop iteration onward, the in-loop byte value is zero.

11. **Nontermination.** If dependencies return and accesses succeed indefinitely, execution remains in the terminal loop rather than returning success.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention and complete ambient entry-state requirements.
- Dependency identities, behavior, ownership effects, and termination.
- Memory map, byte order, alignment, and fault handling.
- Whether addresses denote ordinary memory, overlapping storage, or device registers.
- Exact declared global storage widths and overlaps beyond the represented operations.
- Physical load counts and observability of repeated non-qualified global reads.
- Concurrency, external mutation, and memory-ordering rules.
- Fine-grained ordering not fixed by separate represented operations.
- Complete late-region dependency-argument inventory and semantic contracts.
- Application-level purpose and valid input ranges.
- Effects of omitted regions or uncertain control-flow recovery on actual execution.

These limitations do not justify assuming stable globals, skipping zero-address stores, or treating secondary results as owned allocations.

## Evidence

The supplied static representation establishes the described access widths, separate read occurrences, explicitly ordered effects, unchecked result use, global assignments, and terminal repetition.

For G-B specifically, the representation establishes three later observations in order: retention for a word value shifted left by five; retention after the later clear for two byte-value selections; and a fresh address-producing observation after further calls, another G-C read, a scaled word read, and a word store. The last observation’s scaled destination basis survives another call chain before use.

Arithmetic consequences follow from the stated 32-bit interpretation. Initialization intent remains inference. Supplied annotations about omitted regions and overlapping globals limit the evidence rather than proving layout or reachability.

No runtime tests, external validation, or implementation access beyond the supplied representation have been performed.
