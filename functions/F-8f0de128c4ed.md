<!-- Trusted provenance: F-8f0de128c4ed; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-8f0de128c4ed

## Purpose

F-8f0de128c4ed performs an ordered sequence of indirect dependency calls and memory updates, followed by an unconditional repeating call-and-write cycle. The supplied representation contains no normal return from that cycle.

Established behavior consists of numerical address construction, 8-, 16-, and 32-bit memory accesses, explicit shared-state assignments, and forwarding of dependency results. Repeated accesses remain significant even when their addresses and values coincide.

**Inferred intent:** initialization or clearing followed by persistent processing. No particular device, application service, reset mechanism, or exception-handling role is established. Shared-location labels do not establish their application meaning.

This is a static behavioral contract. It does not establish that the represented operations execute successfully on an ordinary memory map.

## Interface

### Explicit inputs

| Position | Represented type and width | Established use |
|---|---|---|
| First | Opaque 32-bit value | No explicit use in the supplied body. |
| Second | Opaque 32-bit value | No explicit use in the supplied body. |
| Third | Pointer to signed 16-bit storage, treated numerically as a 32-bit address | Direct halfword write; doubled, multiplied, and shifted for calls and other destinations. |
| Fourth | Opaque 16-bit value | Repeated halfword writes during the initial burst. |

The third input is not established to identify an array or a bounded buffer. Its initial pointed-to value is not explicitly read.

Unused explicit arguments are not proof that all corresponding incoming machine state is irrelevant to indirect dependencies.

### Additional effective inputs

The body also references entry state not represented by the four arguments:

- A control-related incoming value contributes to the first indirect target.
- An incoming 32-bit quantity supplies an early argument after a four-bit left shift.
- An incoming signed 16-bit quantity supplies early halfword values after a five-bit left shift.

The four explicit inputs alone therefore do not determine the represented behavior.

### Outputs, termination, and preconditions

There is no explicit return value. Observable outputs are memory accesses, shared-state changes, dependency interactions, and dependency-produced effects.

If all dependencies return and all accesses complete, execution eventually repeats indefinitely. A dependency or access may instead prevent progress; no local handling is supplied.

Successful progression requires callable indirect targets, valid access permissions and alignment for every reached address, usable dependency-produced addresses, and an environment supporting the represented low-address accesses, including address zero. These are environmental requirements, not checks performed by this function.

## Behavior

### Widths and arithmetic

The representation distinguishes 8-bit bytes, 16-bit halfwords, 32-bit words and address-like quantities, and some 64-bit dependency results.

Byte and halfword stores retain the low eight and sixteen bits respectively. Splitting a represented 64-bit result selects its low and high 32-bit portions. Their subsequent address use does not establish pointer validity.

Unsigned right shifts are logical:

- A 22-bit right shift followed by byte truncation selects original bits 22–29.
- Masking a 32-bit quantity to its low 30 bits, then shifting right by 20, yields 0–1023.
- Masking to the low 24 bits, then shifting right by 14, also yields 0–1023.
- An unsigned 32-bit quantity shifted right by 18 yields 0–16383. A subsequent right shift by 19 is necessarily zero.

Unsigned 32-bit operations retain 32-bit results. Many other calculations involve signed 32-bit multiplication or left shifts. Their behavior on overflow, negative operands, or out-of-range signed results is **documented_only**. This contract does not replace them with unbounded arithmetic or assume portable signed wrapping.

### Initial calls and halfword burst

Four indirect calls precede the first direct store. Their explicit argument patterns are, in order:

1. Twice the numerical third input, and the hidden 32-bit entry quantity shifted left by four.
2. No explicit arguments.
3. Twice the numerical third input in both argument positions.
4. No explicit arguments.

The initial burst contains eighteen halfword writes. The first writes the fourth input at twice the input address. The second writes the hidden signed halfword shifted left by five at the input address itself.

Eight ordered pairs follow. Each pair writes first at 128 times the input address, then at 64 times that address:

| Pair | Value at scale 128 | Value at scale 64 |
|---|---|---|
| First | Fourth input | Hidden halfword shifted left by five, truncated |
| Next three | Fourth input | Low halfword of input address shifted left by seven |
| Final four | Zero | Low halfword of input address shifted left by seven |

Aliasing does not eliminate any of these writes.

### Three shared-base reads and six clears

The next clearing burst uses three separate reads of the same shared 32-bit base. All three appear before its first store:

1. The first read is retained for the final four destinations.
2. The second read supplies the destination scaled by 32.
3. The third read supplies the first destination, scaled by 64.

The six halfword zero stores then occur at these destinations, in order:

| Store | Destination |
|---|---|
| First | Third read × 64 |
| Second | Second read × 32 |
| Third | First read × 1048576 |
| Fourth | First read × 524288 |
| Fifth | First read × 1048576 |
| Sixth | First read × 524288 |

This is not a single-snapshot operation. Whether the underlying storage permits different values on consecutive reads is unresolved, but the represented reads and their data dependencies are distinct.

After the burst, a separate shared location labeled `_Reset` receives zero. Further explicit clears of that location separate later call groups. Its declaration and independent storage width are not supplied.

### Early dependency chains and derived halfword writes

Subsequent call groups receive zero tuples, shifted results, and results repeated in multiple argument positions. No explicit success/failure classification precedes their use.

Several chains consume represented 64-bit results. High 32-bit portions shifted left by sixteen become numerical bases for halfword writes. Established destination relationships include:

- Twice a derived base.
- The derived base itself.
- The base plus its low-24-bit extraction shifted right by fourteen.
- 256 times the base.
- A returned offset plus 256 times the base.

Store values include zero, retained halfwords, truncated shifted bases, and a masked extraction shifted left by fifteen before halfword truncation. Some destinations receive duplicate writes. A later burst also uses an extracted base, the original derived base, and scales of 4194304 and 8388608.

Where a defined 32-bit shift constructs a base by shifting left sixteen, its low halfword is zero. Further left shifts followed by halfword truncation can consequently produce zero. That arithmetic observation does not remove the accesses.

After intervening zero-argument calculations and calls, a distinct region performs **twelve halfword zero stores to numerical address zero**, followed by another explicit `_Reset` clear.

A later call chain clears a halfword at twice a normally returned address and then at that address. Four subsequent groups obtain addresses through an additional result channel. The first three groups each perform the doubled-address/address pair twice; the fourth performs it once.

### Selector writes and scaled word slots

After these clearing groups, the shared location labeled `_NotUsed` receives zero through an expression whose input is locally known to be zero. Calls follow; later reads are not thereby known to return zero.

A long region interleaves calls with unsigned-byte selector reads. A selector supplies a numerical byte destination of selector plus 17, therefore address 17–272 inclusive.

Selector sources include calculated bases plus one, doubled or quadrupled retained quantities plus one, and scaled values using factors such as 64, 128, 1024, and 2048. Sources can be reread after calls; these rereads are distinct observations.

Values written include zero, low bytes of shifted dependency results, low bytes of 32-bit memory reads, and bits 22–29 of retained words. Word writes use destinations such as four, eight, sixteen, or larger multiples of numerical quantities, plus 20. Values include retained bases, scaled results, zero, and words read elsewhere.

These relationships do not establish one universal object layout. In particular, a selector-based byte destination is not interchangeable with a direct base-plus-17 destination.

Other established accesses include:

- Byte writes at a calculated base plus 17 and then plus 1, in that order.
- A byte at one retained base plus 17 receiving 8, then later 5, with calls between.
- Separate reads of the word at numerical address 68.
- Reads at an extracted value plus 68.
- Word reads through retained dependency-derived addresses, including a pair at offsets zero and four and an address twelve bytes beyond that base passed to a dependency.

The ordering of operand reads within a compound expression is not independently resolved where the supplied representation does not specify it.

### Retained shared snapshot before the later clearing phase

A meaningful `_NotUsed` snapshot occurs after a word store based on the high portion of a dependency result. That shared read precedes further calls.

The snapshot is retained across those calls and later supplies a word value shifted left by five. That value is written at four times a subsequently returned quantity plus 20. The value comes from the retained snapshot, not a fresh read at the store.

An earlier fresh read of the shared location labeled `Reset_1` also supplies a direct numerical destination: zero is written at that observed value plus 17. This read must not be conflated with an unsigned-byte selector read. Its underlying declaration and width are absent.

### Distinct later byte write at base plus 28

After another call chain, a returned quantity establishes a numerical base equal to four times that return. The function writes the low eight bits of this base at **base plus 28**.

Immediately afterward, it reads an unsigned selector byte at 8388608 times that same return plus one, then writes zero at selector plus 17. A five-call chain follows. The selector source is then reread and another selector-plus-17 zero store occurs.

Thus, the base-plus-28 write precedes both the first selector-based zero store and the intervening call chain. It is not an offset-20 word update or an offset-17 selector write.

### Explicit clearing and subsequent shared-state read order

Later, after further word-derived selector writes and calls, the following dependencies are visible in this order:

1. `_NotUsed` is explicitly assigned zero.
2. Five indirect calls execute.
3. A word zero is written at four times the last returned quantity plus 20.
4. `_NotUsed` is read again and retained.
5. Five more calls execute.
6. A fresh `Reset_1` read supplies a destination plus 17; the low byte of the retained `_NotUsed` observation is written there.
7. Further call chains execute.
8. `Reset_1` is freshly read again. Its observed value is captured, and a byte at that value plus 17 receives bits 22–29 of the retained `_NotUsed` observation.
9. Five calls execute.
10. A 32-bit word is read at **64 times the captured second `Reset_1` value**. This address uses the capture, not a new shared read.
11. That word is written at four times its own numerical value plus 20.
12. `_NotUsed` is freshly read once more. This observation constructs a destination base scaled by **33554432**.
13. Five calls execute.
14. The previously read word is written at that retained destination base plus 20.

Each shared observation has its own lifetime and use. Calls may change the underlying shared storage without changing these retained observations. Conversely, earlier assignments cannot replace later reads with constants.

Subsequent operations reread unsigned selector storage around calls, forward word values, and copy the word at address 68 or at an extracted offset plus 68 into scaled word destinations.

### Explicit assignment before the final preparation

A dependency produces an unsigned 32-bit value. The function shifts it right by eighteen and assigns the result to the shared location labeled `_SupervisorCall`.

This assignment occurs **before** the following indirect call receives that shifted value in three argument positions. Its assigned numerical range is 0–16383, subject to the unresolved declaration of the shared destination. A following call intervenes before another selector-based zero write.

A later dependency result is independently shifted right by eighteen. It is forwarded to a call but is not shown being assigned to `_SupervisorCall` again. Right-shifting either such reduced local quantity by nineteen yields zero; that fact does not establish persistence of the earlier shared assignment.

Further preparation writes a retained selector into a scaled word slot, performs zero and scaled-result word writes, and enters the final cycle.

### Final unconditional cycle

Immediately before repetition, a retained numerical base is zero. The function derives a 32-bit quantity by shifting a dependency result left by two, reads an unsigned selector byte at address one, and writes the derived quantity’s low byte at selector plus 17. It also retains that quantity separately for extraction.

Every cycle has two ordered groups of five indirect calls:

- The first begins with the current derived quantity and the retained selector shifted left by eighteen.
- Its fifth call returns a quantity used, shifted left by two, as the first argument of the second group.
- Between groups, the function rereads the selector byte at address one and writes at the new selector plus 17.
- The second group’s fifth result, shifted left by two, becomes the next cycle’s current derived quantity.

The first between-group write uses bits 22–29 of the initially retained extraction quantity. At the end of that cycle, the separate extraction quantity becomes zero. Every later between-group write therefore writes zero, though its destination may change on each reread.

There is no exit condition, completion flag, cancellation check, or return in the represented cycle.

## Side effects

Direct effects include byte, halfword, and word writes; reads used for numerical address construction; and explicit assignments to shared storage.

Access order matters because destinations can alias, repeated writes may be independently observable, storage may be device-backed, and dependencies may modify subsequently read memory. No atomicity, barrier, concurrency, or interrupt-safety guarantee is established.

No direct allocation or release operation is identified. Dependencies are not thereby known to avoid allocation or release. No ownership transfer, borrowing duration, retained lifetime, or release obligation is established for any address-like value.

There is no explicit error return, rollback, cleanup, or recovery path. If execution stops at a dependency or access, preceding effects have already occurred. Fault and recovery behavior are **documented_only**.

## Dependencies

**F-opaque-01** is a document-local opaque reference to the unresolved indirect dependency set. It does not mean that all call sites share one target.

Established interactions include zero through four explicit arguments, 32-bit result forwarding, splitting represented 64-bit results, and consumption of additional result-channel state.

Target identities, effective calling conventions, true arities, register preservation, global preservation, ownership behavior, failure semantics, and termination are **documented_only**. Similar call patterns do not prove equivalent dependencies. No dependency is assumed to preserve shared memory.

## Acceptance examples

These are conditional static examples, not executed tests. Each requires successful preceding calls and permitted accesses.

1. **Initial burst.** With input address 256, fourth input 4660, and hidden signed halfword 3, the first writes are halfword 4660 at address 512 and halfword 96 at address 256. Pair destinations are 32768 and 16384; the address-derived halfword is 32768.

2. **Initial aliasing.** With input address zero, all eighteen initial halfword stores target zero. Preserving only the final value is insufficient.

3. **Separate shared-base observations.** If the three consecutive base reads yield 1, 2, and 3 respectively, the six zero-store destinations are 192, 64, 1048576, 524288, 1048576, and 524288. Using one observation for all six does not match the represented dependencies.

4. **Explicit null-address accesses.** Reaching the zero-valued clearing region requires twelve distinct halfword zero stores at address zero. Skipping them because the address is null changes behavior.

5. **Retained shared snapshot.** If the earlier `_NotUsed` snapshot yields 3 and a dependency later changes that storage to 7, the associated shifted word store still receives 96, provided the shift is defined.

6. **Clear does not determine reread.** If `_NotUsed` is cleared, a subsequent dependency changes it to 9, and the specified later read observes 9, the direct byte write through the following fresh `Reset_1` destination receives 9, not zero.

7. **Captured destination versus fresh state.** If the later captured `Reset_1` observation is 8, the subsequent word-read address is 512 even if intervening calls change `Reset_1` to 16. If the later fresh `_NotUsed` read is 2, its retained destination is 67108884 after adding 20.

8. **Base-plus-28 write.** A return of 65 gives base 260. The distinct byte store writes 4 at address 288 before the selector-based zero store and following calls. Later aliasing may overwrite that byte.

9. **Shared assignment ordering.** A returned unsigned value of 0xFFFFFFFF becomes 16383 after shifting right by eighteen. `_SupervisorCall` receives that value before the next call receives three arguments of 16383. A dependency may subsequently change the shared storage.

10. **Selector and truncation.** An unsigned selector of 255 gives destination 272. A word value of 0x123456AB used for a byte store supplies 0xAB, independent of how that already-read word was assembled.

11. **Cycle transition.** An initial extraction quantity of 0xAB000000 and selector reread of 9 produce byte 0xAC at address 26. A second-cycle selector reread of 12 produces zero at address 29.

12. **No ordinary completion.** If dependencies continue returning and accesses succeed, repetition continues indefinitely. Successful return after a fixed cycle count would differ from the supplied control flow.

## Uncertainties

The following remain **documented_only**:

- Complete entry state and actual calling convention.
- Dependency identity, preservation rules, ownership, failures, and termination.
- Whether multiword results represent true 64-bit returns or paired machine results.
- Executable signed-overflow and signed-left-shift semantics.
- Byte order, alignment, access permissions, and fault behavior.
- Independent declarations, widths, volatility, and aliasing of shared locations.
- Whether low numerical addresses are mapped memory, devices, or invalid.
- Application meaning of repeated offsets and scales.
- Effects of omitted material and correspondence between represented and executable control flow.

These limits prevent claims of safe ordinary-pointer invocation, successful initialization, idempotence, or preservation of external state.

## Evidence

**Established static evidence:** the supplied body supports the input widths, hidden entry-state references, ordered store bursts, three separate initial shared-base reads, explicit shared assignments, retained and fresh shared observations, base-plus-28 byte write, result splitting, selector rereads, and unconditional final repetition.

**Inferred intent:** clearing or initialization followed by persistent processing. This is not an acceptance requirement.

**Evidence limits:** annotations about omitted regions and overlapping symbols are contextual data, not independent proof of executable reachability or storage layout. No dependency implementation, caller contract, executable instruction stream, or memory map was supplied.

**Verification status:** no runtime tests have been performed. All examples are conditional deductions from the supplied static representation.
