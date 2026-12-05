<!-- Trusted provenance: F-eff16fe84fbb; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-eff16fe84fbb

## Purpose

F-eff16fe84fbb performs an ordered sequence of indirect calls, shared-state accesses, and calculated-address memory writes, then enters an unconditional repeating call-and-write sequence. The supplied representation contains no normal return path.

Its established effect is continued execution with state mutation, not production of a result. Direct memory accesses include 8-bit, 16-bit, and 32-bit operations. Addresses depend on explicit arguments, implicit execution state, shared-memory observations, dependency results, and unsigned bytes read from memory.

**Inferred intent:** the opening clears and repeated store pairs could serve initialization, followed by continuous servicing. No particular device, protocol, or subsystem purpose is established. Descriptive labels on shared locations do not establish processor or hardware semantics.

This contract distinguishes visible static evidence from inferred intent and **documented_only** uncertainties. No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented form | Established use |
|---|---|---|
| First argument | Opaque 32-bit value | No visible direct use. |
| Second argument | Opaque 32-bit value | No visible direct use. |
| Third argument | Pointer to a signed 16-bit quantity, converted to a 32-bit numeric address | Store destination and operand in address multiplication and shifts. |
| Fourth argument | Opaque 16-bit value | Payload for opening halfword stores. |

The initial contents at the third argument are not visibly read. The argument does not establish an ordinary array interface: multiplying its numeric address by 64 calculates an absolute address, not an offset of 64 elements.

### Implicit inputs

Execution additionally depends on:

- An incoming control-address value used to form the first indirect target.
- An incoming 32-bit register-derived value and signed 16-bit register-derived value.
- A shared 32-bit seed, observed three times before its clearing stores.
- Shared reset, auxiliary, selector, and supervisor locations.
- A 32-bit datum read at fixed numeric address 0x44.
- Memory at numerous calculated addresses, including unsigned selector bytes.
- Dependency results represented as 32-bit values, 64-bit values, or additional register-derived outputs.

The actual calling convention and validity of the implicit inputs are **documented_only**. The explicit arguments alone do not determine execution.

### Output, completion, and preconditions

No return value or normal completion is established. If preceding calls return and accesses succeed, execution reaches the final loop and continues indefinitely.

There is no visible status result, cancellation input, timeout, validation failure, or recovery interface.

Progress requires supported accesses at every encountered destination and successful continuation through preceding dependencies. A writable allocation at the third argument is insufficient: the function also accesses multiplied addresses, low numeric addresses, shared locations, and dependency-derived destinations.

Address mapping, alignment requirements, access permissions, and fault behavior are **documented_only**.

## Behavior

### Widths and arithmetic

For the address relationships below:

- \(P\) denotes the third argument’s 32-bit numeric address.
- \(V\) denotes the fourth argument’s 16-bit bit pattern.
- \(H\) denotes the low 16 bits of the incoming signed halfword shifted left by five.
- \(L\) denotes the low 16 bits of \(P\) shifted left by seven.

These are specification notation, not implementation identifiers.

Byte and halfword stores retain only the low eight and sixteen bits respectively. Represented 64-bit results are split into 32-bit low and high halves. Unsigned right shifts are logical.

**Arithmetic qualification:** 32-bit wrapping address arithmetic is the apparent machine model, but underlying instruction semantics are unavailable. Signed multiplication and signed left shifts do not establish portable-language overflow behavior. Conclusions requiring overflow or signed-shift interpretation are conditional on the corresponding machine semantics.

Repeated accesses remain observable operations even when their final values coincide. Aliasing can make order significant.

### Opening calls and halfword stores

Four indirect calls precede the first explicit store.

The first receives twice \(P\) and the incoming 32-bit implicit value shifted left by four. The third receives twice \(P\) in both visible argument positions. The second and fourth have no explicit arguments in the representation; this does not prove that their actual calling convention consumes no incoming register state.

The opening halfword write trace is:

| Order | Destination | 16-bit payload |
|---|---|---|
| 1 | \(2P\) | \(V\) |
| 2 | \(P\) | \(H\) |
| 3–4 | \(128P\), then \(64P\) | \(V\), then \(H\) |
| Next three pairs | \(128P\), then \(64P\) | \(V\), then \(L\) |
| Final four pairs | \(128P\), then \(64P\) | Zero, then \(L\) |

There are 18 stores. In particular, \(128P\) receives four writes of \(V\), followed by four zero writes, interleaved with the corresponding writes to \(64P\).

### Three seed observations and clearing

After the opening stores, the shared seed is read **three separate times before the first seed-derived clearing store**.

Let \(S_1\), \(S_2\), and \(S_3\) denote those observations in read order. No calls or stores intervene between the three reads. The first observation is retained for the final four destinations; the second supplies the second destination; the third supplies the first destination.

The six subsequent stores all write 16-bit zero:

| Store order | Numeric destination |
|---|---|
| 1 | \(64S_3\) |
| 2 | \(32S_2\) |
| 3 | \(1{,}048{,}576S_1\) |
| 4 | \(524{,}288S_1\) |
| 5 | \(1{,}048{,}576S_1\) |
| 6 | \(524{,}288S_1\) |

This is not a single-snapshot operation. Conversely, separate reads do not establish that the observations differ. The representation supplies neither a required difference nor a reason to infer one.

A shared reset-labelled location is then assigned zero. Its exact access width is unresolved from the supplied declarations. Further zero assignments occur between later call groups. These are individual writes, not an invariant that the shared location remains zero across dependencies.

### Call-mediated result preparation

Subsequent call groups pass zeros, retained results, shifted results, and halves of represented 64-bit results. One 32-bit result is passed both unchanged and shifted left by eight.

No visible status check gates the later use of these results. Dependency-derived quantities are used as addresses and payloads without established range validation.

Several groups pass a low 32-bit result half, its high half, and a retained shifted quantity onward. Additional calls intervene before memory writes. Those calls cannot be assumed free of shared-state or pointed-to-memory effects.

### Result-derived halfword writes

The middle halfword region repeatedly constructs an address from a result’s high 32-bit half shifted left by sixteen. For such a derived address \(A\), visible destination relationships include:

- \(2A\).
- \(A\).
- \(A + ((A \mathbin{\&} 0x00FFFFFF) \mathbin{\gg} 14)\).
- \(256A\).
- A returned 32-bit quantity added to \(256A\).

These are numeric address calculations, not established structure fields or array indexing.

The region writes explicit zeros, truncated shifted values, and payloads retained from earlier groups. Some doubled destinations are written repeatedly before the corresponding write at the original address.

Under 32-bit wrapping semantics, an address formed by shifting left sixteen has its low sixteen bits clear. Consequently, several halfword payloads obtained by shifting that address further left truncate to zero. This does not remove the associated accesses or intervening calls.

One payload masks a retained quantity with 0x3FFFFFFF, shifts right by twenty, then left by fifteen before halfword truncation. A related later payload is explicitly zero. These remain distinct payload definitions even where their observed values coincide.

Later stores use an address formed by masking a retained address to 24 bits and shifting right by eight. Stores occur at twice that new address and at the address itself. Other pairs use the earlier address directly. Four further halfword clears alternate between multipliers 8,388,608 and 4,194,304 applied to its unsigned upper sixteen bits.

### Explicit zero-address accesses

A later region explicitly sets relevant working quantities to zero and passes zero-valued expressions through several calls. Their visible local values are not replaced by dependency results.

The following twelve consecutive halfword stores therefore have both numeric destination zero and payload zero in the represented arithmetic.

These accesses cannot be omitted because address zero would be invalid in a conventional hosted process. Whether it is writable, mapped to a device, ignored, or faulting is **documented_only**.

A subsequent result-producing sequence supplies another address. Zero is written first at twice that address, then at the address itself.

Four later call groups expose additional register-derived destination outputs. The first three each perform two repeated pairs of halfword zero stores, doubled destination first and original destination second. The fourth performs one pair. Their conventional return signatures are unresolved.

### Byte selection and 32-bit fields

The later region interleaves byte reads, byte writes, word accesses, and call groups.

A recurring relationship reads an **unsigned byte** from a calculated source address and writes a byte at the numeric address equal to that observed value plus seventeen. The selected destination therefore ranges from 17 through 272 inclusive. It is not established as a field of the object containing the selector byte.

Visible access relationships include:

| Relationship | Width and use |
|---|---|
| Calculated source plus 1 | 8-bit selector read |
| Observed unsigned byte plus 17 | 8-bit payload write |
| Calculated base plus 20 | 32-bit read or write |
| Calculated base plus 4 | 32-bit read |
| Calculated base plus 28 | 8-bit write |
| Derived record offsets 0 and 4 | 32-bit reads |
| Derived record offset 12 | Address passed to dependencies |

These observations do not establish complete record sizes, allocation bounds, or ownership.

Many payloads are low bytes of 32-bit fields or shifted dependency results. Others are explicit zero or high-part extractions. A source byte may be reread after calls, selecting a different destination for a later write.

Some expressions contain both a word payload read and a selector-byte read. Their placement establishes both reads before the resulting store, but does not independently establish a machine-level order between those operand reads.

Word destinations include multiples of dependency results followed by an offset of twenty. Multipliers include 4, 8, 16, and larger powers of two. Payloads include retained observations, scaled results, zeros, and newly read memory values.

### Retained destination and fixed-address datum observations

A retained address is used directly for two byte writes at offset seventeen. This differs from selecting a destination through an unsigned byte.

The meaningful order is:

1. A 32-bit value at the retained address is read and shifted left by ten for a later call argument.
2. The byte at the retained address plus seventeen is written with 8.
3. The 32-bit datum at **fixed numeric address 0x44** is read for the following indirect call. That call receives the shifted retained-address value in its first and third visible argument positions and this fresh datum observation in its second.
4. Four further indirect calls occur.
5. The same retained destination byte is written with 5.
6. The fixed-address datum at **0x44 is read again** for the following call, as its second visible argument. Its first argument is a newly returned 32-bit quantity shifted left by two.

The observations after the writes of 8 and 5 are separate reads. Calls separate them; one retained datum value cannot substitute for both. The representation does not require either equality or inequality between their values.

Much later, after additional calls and memory effects, the fixed-address datum at 0x44 is read a **third time**, now as the payload of a 32-bit store.

For this later pair of word transfers, let \(R\) denote the relevant 32-bit dependency result and let
\(Q = (R \mathbin{\&} 0x3FFFFFFF) \mathbin{\gg} 20\).

- The third fixed-address observation supplies a word store at \(8R+20\).
- A group of five indirect calls follows.
- A new 32-bit read at **calculated address \(Q+0x44\)** supplies a word store at four times a subsequent result, plus twenty.

Here \(Q\) ranges from 0 through 1023. The calculated source consequently ranges from 0x44 through 0x443. It is not inherently aligned.

The calculated-source read is distinct from the three fixed-address reads. If \(Q=0\), it happens to target 0x44, but is still a later fresh observation separated by calls.

### Shared-state rereads and final setup

The shared auxiliary location is explicitly cleared in multiple phases and later read again. Calls intervene, so later observations are not established as zero.

The shared selector is also observed at distinct points. Some uses retain an earlier observation across calls; others read it anew. These cannot be conflated.

Near final setup, an unsigned 32-bit result logically shifted right by eighteen is assigned to the supervisor-labelled shared location. The assigned value is between zero and 16,383 inclusive.

A retained value reduced in this manner, when logically shifted right another nineteen bits, yields zero. This does not imply that calls receiving the zero have no effects.

Remaining setup includes byte clears, word writes using retained selector observations, explicit zero payloads, and scaled dependency results.

### Unconditional final loop

Before loop entry, a retained indexing quantity is zero. An unsigned byte is read at numeric address one. A 32-bit call result shifted left by two supplies the low-byte payload written at the observed selector plus seventeen.

Each iteration has two ordered groups of five indirect calls:

- The first group begins with the current shifted result and the most recently observed selector shifted left by eighteen.
- After that group, the selector byte at address one is reread.
- A byte is written at this new observation plus seventeen.
- The second group begins with its immediately preceding result shifted left by two.
- Its final result, shifted left by two, supplies the next iteration’s first argument.

The first iteration’s in-loop byte payload is the initial shifted value logically shifted right by twenty-two and truncated to eight bits. At iteration end, the retained payload source is set to zero. Thus corresponding in-loop writes from the second iteration onward have zero payload, but still use fresh selector observations.

No visible loop exit exists.

## Side effects

Direct effects include ordered mixed-width memory accesses, repeated stores, shared-state mutation, and indirect calls before and throughout the infinite loop.

No explicit allocation, release, reference counting, or ownership transfer is established. Passing pointer-like values does not prove borrowing, retention, release, or exclusive access. Dependencies are not assumed to preserve globals or pointed-to memory.

No rollback or compensating action is visible. If a call does not return or an access fails, earlier effects may already have occurred.

Atomicity, synchronization, memory barriers, reentrancy, thread safety, and interrupt safety are **documented_only**.

## Dependencies

The supplied opaque identity mapping establishes only **F-eff16fe84fbb**. No resolved opaque identities are supplied for the indirect dependencies; none are invented here.

Established call-site properties are limited to:

- Targets formed from incoming control state or fixed control-address expressions.
- Zero through four visible arguments.
- Results consumed as 32-bit quantities or two halves of a 64-bit quantity.
- Additional register-derived outputs used without a resolved conventional signature.
- Results influencing subsequent calls, addresses, and payloads.

Target equivalence, actual signatures, memory ownership, global-state preservation, failure conventions, and termination are **documented_only**.

## Acceptance examples

These examples are conditional static requirements, not executed tests.

1. **Opening trace:** if the opening calls return and destinations are accessible, the first stores are halfword \(V\) at \(2P\), then halfword \(H\) at \(P\). Neither requires reading the initial halfword at \(P\).

2. **Opening aliasing:** if \(P=0\) and address zero supports the accesses, all eighteen opening stores target zero. Their ordering remains part of the contract.

3. **Separate seed observations:** if the three reads observe 1, 2, and 3, the first two clearing destinations are 192 and 64; the remaining four alternate between 1,048,576 and 524,288. This conditional example does not require the seed observations to differ in ordinary execution.

4. **Equal seed observations:** if all three reads observe \(S\), the six destinations reduce to \(64S\), \(32S\), and the two larger multiples repeated twice. The three reads still remain distinct observations.

5. **Selector boundaries:** an observed byte of 255 selects destination 272; zero selects 17. No sign extension applies.

6. **Fixed datum changes:** if the reads following the retained byte writes of 8 and 5 observe different words, each following call receives its respective observation. The much later word store uses the third fixed-address observation, not either earlier value.

7. **Calculated-source distinction:** if \(R=0x00100000\), then \(Q=1\), so the later calculated word source is 0x45, not 0x44. Execution remains conditional on that access being supported. If \(R=0\), the source is 0x44 but must still be read anew.

8. **Narrowing:** a word payload of 0x123456AB supplying an ordinary byte store produces 0xAB.

9. **Shared-state modification:** a dependency’s change to auxiliary state after a clear may be observed by a later load. The earlier zero write does not authorize replacing that load with zero.

10. **Final loop:** successive selector observations of 2 and 7 select destinations 19 and 24. From the second iteration onward, corresponding in-loop payloads are zero.

11. **Interrupted progress:** if a required dependency never returns, subsequent writes and loop entry are not required. No timeout or recovery behavior is established.

## Uncertainties

The following remain **documented_only**:

- Actual calling convention, implicit-register validity, and dependency signatures.
- Instruction-level overflow, signed-shift, alignment, and endianness semantics.
- Widths and overlap of incompletely declared shared locations.
- Meaning and accessibility of numeric addresses, particularly low addresses.
- Complete layouts, allocation bounds, and device-specific effects.
- Dependency side effects, ownership, errors, and termination.
- Machine-level ordering not resolved by compound operand expressions.
- Behavior of omitted regions and correspondence with complete executable control flow.

These gaps do not establish validation, retries, fallbacks, or successful completion.

## Evidence

The supplied static representation establishes the opening eighteen-store trace; three separate seed reads before six clears; result splitting; mixed-width calculated-address accesses; shared-state rereads; three meaningful fixed-address word observations at 0x44; the subsequent distinct calculated-source word read; and the unconditional final loop.

Comments reporting omitted regions and overlapping symbols are untrusted analytical annotations, not independent proof of runtime behavior.

No tools, implementation access, instruction-level inspection, dependency resolution, memory-map validation, or runtime testing were used. Arithmetic simplifications and acceptance examples are static deductions subject to the stated qualifications.
