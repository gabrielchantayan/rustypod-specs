<!-- Trusted provenance: F-fbab00fd6da5; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-fbab00fd6da5

## Purpose

F-fbab00fd6da5 performs an ordered chain of indirect invocations, constructs arguments from explicit inputs and implicit machine state, and then performs mixed-width memory mutations before a final unresolved control transfer.

The supplied static representation does not establish an application-level purpose. In particular, recurring offsets and character-like constants do not establish formatting, serialization, allocation, initialization, or collection management.

This contract distinguishes:

- **Established static evidence:** represented inputs, transformations, accesses, and their visible ordering.
- **Inferred intent:** interpretations not required for acceptance.
- **documented_only:** unresolved behavior that cannot safely be made executable from the supplied evidence.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Visible use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the visible body. |
| Second argument | 32 bits | No explicit use in the visible body. |
| Third argument | Signed 32 bits | Shifted left by 10 for an early indirect invocation. |

The first two arguments are not established as irrelevant: indirect invocations with incomplete interfaces may observe incoming machine state.

There is no visible validation of the third argument. Negative inputs, high-bit loss, and signed-shift semantics are not handled by an explicit rejection path.

### Implicit inputs

Execution also depends on:

- An incoming link-related value used to form the first invocation target.
- Two incoming unsigned 32-bit machine values outside the represented argument list.
- Primary and secondary dependency-result channels.
- Results represented as 64-bit quantities.
- Fixed-address globals, including overlapping storage.
- Memory reached through computed addresses and loaded values.

The explicit argument tuple therefore does not determine the observable outcome.

### Output and completion

No explicit return value is represented. Observable outputs consist of invocations, memory accesses, state changes, and the concluding unresolved invocation.

A return follows that invocation in the representation. Normal completion requires every preceding operation, including the final target, to complete normally. No status code, returned object, or returned ownership is established.

### Preconditions

Reaching normal completion requires executable reached targets, usable implicit result channels, and a memory environment supporting every reached address and access width. Alignment and low-address mapping requirements are environmental preconditions, not checks performed by this function.

Ordinary protected process memory may be incompatible with the fixed low-address accesses. No null, bounds, overflow, or alignment validation is visible.

## Behavior

### Ordering and arithmetic model

The visible body is a straight-line sequence with no represented data-dependent loop or ordinary conditional branch. Dependencies may nevertheless branch, fail, or not return.

The indirect preparation chain precedes the direct-memory mutation region. No ordinary dependency invocation intervenes within that region before the final unresolved transfer.

Calls without explicit arguments do not have a verified zero-argument interface. An ignored primary result does not make a call removable: secondary results and external effects may matter.

Widths of 8, 16, 32, and 64 bits appear in the representation. Explicit byte loads produce unsigned values from 0 through 255; byte and halfword stores retain the low 8 and 16 bits respectively. This byte-load rule does **not** apply automatically to undeclared globals.

For conditional arithmetic examples, **32-bit machine arithmetic** means retaining the low 32 bits of additions, multiplications, and left shifts. Many represented expressions involve signed intermediates; this interpretation is not a claim of portable signed-overflow behavior.

Unsigned right shifts are logical. Wide-result shifts by 32, 34, 36, and 44 select different fields. Address calculations include scaling by 2, 4, 8, 256, and 33,554,432, and subtraction by 150.

A late signed right shift uses a count derived from the low byte of a computed value. Negative-value right-shift behavior and counts of 32 or greater remain **documented_only**.

### Invocation preparation

Three indirect invocations precede the first invocation with explicit arguments.

That invocation receives the third argument shifted left by 10, an incompletely specified secondary result, and the upper byte of an implicit unsigned 32-bit input.

The subsequent chain combines:

- Prior results shifted left by 8 or 15, with additional shifts elsewhere.
- Progressively right-shifted portions of the extracted upper byte.
- A second implicit unsigned input shifted right by 2.
- Low and high portions of represented 64-bit results.
- Masked and repositioned fields.
- Explicit zeros and secondary-result values.

The upper-byte extraction yields 0–255. Its successive right shifts by 3 yield 0–31 and then 0–3. Further right shifts can therefore produce zero independently of dependencies.

Later preparation includes masked fields of 11, 13, 17, 19, 20, 21, and 24 bits. A represented zero retained across calls supplies multiple explicit zero-valued arguments; those invocations still occur.

These are bit-selection relationships, not evidence of a protocol or object format. The complete preparation-call trace and target identities are **documented_only** here.

### Initial direct-memory effects

The following descriptive quantities identify value relationships, not source identifiers:

- **Wide result:** the last represented 64-bit dependency result before direct writes.
- **High word / low word:** its upper and lower 32-bit portions.
- **Shifted base:** an earlier result multiplied by 33,554,432.
- **Shifted address:** another retained result shifted left by 25.
- **Compact index:** an earlier result shifted left by 8, masked to 15 bits, then logically shifted right by 6.
- **Compact base:** twice the compact index.

Under 32-bit machine arithmetic, the compact index is a multiple of 4 in 0–508; the compact base is a multiple of 8 in 0–1,016.

The first effects have the following ordered relationships:

1. A word at high-word offset 20 receives the shifted address.
2. A byte at shifted-address offset 9 receives the low byte of the high word.
3. A word at 256 times the low word plus 84 receives the shifted base.
4. The byte at shifted-address offset 9 receives the low byte of the shifted address.
5. Shifted-base offset 20 is cleared as a word, then shifted-base offset 5 is read explicitly as a byte.
6. Compact-base offset 20 is cleared as a word.
7. The saved byte is widened to a word at shifted-base offset 52.
8. Shifted-base offset 20 is read as a word.
9. Compact-base offset 20 is cleared again, followed by two byte stores at compact-base offset 21 using the low byte of that read-back word.

The shifted address has 25 zero low bits under the conditional arithmetic model, so its low byte is zero. Both writes to its offset 9 remain distinct events.

The read-back word cannot unconditionally be replaced with zero. Intervening writes can alias its storage.

### Global-derived and field-oriented mutation

After the initial effects, the global at fixed address 5 is read and its value is converted to an unsigned 32-bit quantity for use as a base. **Its declaration is not supplied. Its memory-read width, signedness, and extension or truncation behavior are unresolved.** The conversion does not establish a byte load or a 0–255 range.

Fixed address 1 then receives the low byte of the compact base. Subsequent accesses include a byte at offset 21 and words at offset 84 from the converted global-derived base.

An important retained word is the value read from that base’s offset 84 before that location is overwritten. Call it the **seed word**. Later scaled addresses derive from this snapshot, not from an automatically refreshed read.

The field-oriented section uses words at offsets 4, 20, 36, 52, 68, 84, 100, and 116, together with explicit byte accesses at offsets including 5, 9, 13, 17, and 21. These are access offsets, not a verified structure declaration.

Observable relationships include:

- Repeated writes to the same destinations.
- Self-address-shaped word stores.
- Offset-116 words used as further bases.
- Explicit byte loads used as small address bases.
- An explicit byte load at offset 5 repeated after intervening writes.
- A word at fixed address 84 receiving twice the seed word.
- A byte at fixed address 21 receiving the low byte of the compact base.
- Words followed by byte writes inside overlapping regions.

The repeated offset-5 loads must observe their respective points in the mutation sequence; they are not interchangeable snapshots.

### Constants and repeated mutation region

For this region, define:

- **Adjusted value:** four times the seed word minus 150.
- **Adjusted base:** four times the adjusted value.
- **Link word:** a word obtained through an explicit byte-derived base’s offset 116 late in the preceding field mutations.
- **Doubled link:** twice the link word.
- **Scaled link:** four times the link word.

Numeric value 58 is stored through three different widths: a byte at four times the link word, a halfword at eight times the link word, and a word at scaled-link offset 32.

Adjusted-base offset 32 subsequently receives word values 32, 47, an unsigned byte loaded from adjusted-base offset 4, and 32 again, in that order.

A 32-bit global at fixed address **0x087FBBBC** is then read and retained as the **region base**. This read occurs **before** the word store of 32 at fixed address 96. The repeated region uses the retained region base; later computed writes do not cause it to be reloaded.

The repeated relationship consists of four ordered writes:

- A word at an eightfold-scaled destination’s offset 84 receives the scaled link.
- A byte at region-base offset 25 receives the low byte of the adjusted base.
- A byte at adjusted-base offset 17 receives the low byte of the region base.
- A word at region-base offset 52 receives the eightfold-scaled value.

The first group uses eight times the seed word. The following repeated groups use eight times the adjusted value. No traversal of distinct elements is established. Exact repeated-group multiplicity is **documented_only** in this contract; replacing the run with one final-state assignment is not justified for access-sensitive observers.

### Final-region snapshots and the fixed-address-58 write

The final region begins with two ordered reads:

- A represented 32-bit global value at fixed address **169**, retained as the **169 snapshot**.
- A word at scaled-link offset **116**, retained as the **link-field snapshot**.

Next, fixed address **58** receives a byte derived, under 32-bit machine arithmetic, from **eight times the adjusted value plus 48**, truncated to 8 bits.

Only **after this byte write** are the following words retained:

- The word at doubled-link offset **20**, the **saved offset-20 word**.
- The word at adjusted-base offset **4**, the **saved offset-4 word**.

Consequently, the address-58 write can affect either retained word if the accesses overlap. It cannot be omitted or moved after those reads.

### Final mutations and fresh reads of address 103

The next group writes bytes at doubled-link offset 13 and adjusted-base offsets 8, 13, and 9. Offset 8 receives **108**. The other bytes use the retained low bytes of the adjusted base and region base. Doubled-link offset 84 receives the doubled link as a word.

Fixed address **103** then receives the low byte of the 169 snapshot.

The function next reads doubled-link offset 68 as a signed 32-bit word, called the **shift source**, and copies a **fresh read of the global at address 103** to fixed address **33**. This copy is not specified as a copy directly from the retained 169 snapshot.

The shift source supplies a byte at adjusted-base offset 16 and a word at region-base offset 84. A byte at doubled-link offset 1 receives its signed right-shifted value, using the low eight bits of the adjusted base as the shift count. Region-base offset 84 is then overwritten with the adjusted base.

Further effects preserve these relationships and order:

- Adjusted-base offset 64 is read as a word.
- Region-base offset 116 receives the saved offset-4 word.
- The saved offset-64 word is written at adjusted-base offset 16, covering the earlier byte there.
- Region-base offset 68 receives the doubled link.
- Adjusted-base offset 9 receives another **fresh address-103 read**.
- Doubled-link offset 9 receives the low byte of the adjusted base.
- Adjusted-base offset 68 receives the **169 snapshot**, without re-reading address 169.

A word is then loaded from adjusted-base offset 84, called the **late base**. Adjusted-base offset 9 receives yet another **fresh address-103 read**.

Computed writes occur between the address-103 reads. They may alias address 103. Therefore, the copy to address 33 and the two later byte stores need not contain the same byte, and none may be assumed to use the originally stored address-103 value.

The low byte of the link-field snapshot is written at late-base offset 13 and, later, doubled-link offset 17. Between those writes, doubled-link offset 84 receives the saved offset-20 word and adjusted-base offset 20 is read as a word.

Adjusted-base offset 9 then receives the low byte of the late base, and adjusted-base offset 68 receives the late base as a word.

### Final linkage and invocation

The closing accesses retain a word from doubled-link offset 4, called the **terminal base**. A halfword value **101** is stored at twice that base before its offset-100 word is read.

The late base receives the low byte of the earlier adjusted-base offset-20 read at offset 17 and a word value **100** at offset 84.

The remaining order is significant:

- Terminal-base offset 116 is read and retained.
- Doubled-link offset 100 is read as another destination base.
- Doubled-link offset 9 receives the low byte of the terminal base.
- The newly loaded destination’s offset 84 receives the terminal-base offset-100 word.
- A word at twice that offset-100 word receives the destination base.

The final unresolved target receives four represented arguments:

1. Numeric value **114**.
2. The retained terminal-base offset-100 word.
3. The saved doubled-link offset-20 word.
4. The late terminal-base offset-116 word.

No rollback, post-transfer validation, or explicit result processing is visible.

## Side effects

Direct accesses include fixed-address and computed-address reads and writes. Explicit computed accesses use 8-, 16-, and 32-bit widths; undeclared-global load widths must not be inferred solely from conversions.

Word and byte effects may overlap. Endianness determines the numeric word resulting from a partial byte overwrite. Some fixed-address word accesses are unaligned under common rules.

No allocation, release, ownership transfer, or object boundary is established. Dependencies may alter memory, globals, or ownership; this contract assumes neither preservation nor release.

No explicit error-reporting or recovery path appears. A fault or nonreturning invocation can leave prior effects committed. Atomicity, rollback, idempotence, reentrancy, and thread safety are not established.

## Dependencies

Only **F-fbab00fd6da5** has a supplied opaque function ID. No separate dependency identity is available, so no additional function IDs are invented.

| Dependency surface | Established evidence | Unresolved behavior |
|---|---|---|
| Initial indirect target | Derived from incoming link-related state | Identity, complete inputs, convention, effects |
| Preparation targets | Ordered invocations with up to four represented arguments and several result channels | Target equivalence, complete interfaces, memory effects |
| Final unresolved target | Four represented arguments beginning with 114 | Dispatch mechanism, return behavior, ownership effects |

Similar target expressions do not prove identical callees. No dependency is assumed to preserve globals or memory.

## Acceptance examples

These are conditional static examples, not executed tests.

1. **Explicit argument placement.** With third argument 1, its early shifted argument is 1,024. Three invocations still precede that use.

2. **Upper-byte selection.** An implicit input of 0xAB123456 yields 171. Right shifts of that extracted byte by 2 and 3 yield 42 and 21 respectively.

3. **Compact boundary.** Under 32-bit machine arithmetic, an all-ones contributing result yields compact index 508 and compact base 1,016, not index 511.

4. **Undeclared global.** A contract requiring fixed address 5 to return an unsigned byte is unsupported. Only conversion of its global value to unsigned 32 bits is established.

5. **Address-58 aliasing.** If the adjusted value is 2, the address-58 byte is 64. If doubled-link offset 20 overlaps address 58, its subsequent retained word reflects that write according to the environment’s byte order.

6. **Region-base snapshot.** An access trace places the region-base global read before the word write at address 96. Later writes use the retained base even if its global storage is subsequently overwritten.

7. **Address-103 refresh.** If an intervening computed write changes address 103, the next represented read uses that changed value. Reusing the originally stored low byte of the 169 snapshot is not acceptable.

8. **Address-169 retention.** A later mutation of address 169 does not change the retained value used for the specified adjusted-base offset-68 store.

9. **Width-sensitive effects.** The byte, halfword, and word stores of 58 remain distinct accesses. They are not one character-output event.

10. **Partial completion.** If a memory access faults, earlier effects need not be undone. Neither later accesses nor the final invocation are guaranteed.

## Uncertainties

The following remain **documented_only**:

- Application purpose and complete calling convention.
- Dependency identities, complete preparation-call trace, and secondary-result guarantees.
- Whether represented wide results are true wide returns or paired channels.
- Exact repeated-store multiplicity.
- Undeclared-global load widths, particularly address 5, and associated extension behavior.
- Endianness, alignment, mappings, concurrency, and access-sensitive memory semantics.
- Signed overflow, negative right shifts, and oversized shift counts.
- Object layouts, alias relationships, ownership, and complete-path reachability.
- Whether the final operation is an ordinary returning call or another transfer mechanism.

These unknowns do not negate the established ordering of the address-58 write, region-base snapshot, address-169 snapshot, or fresh address-103 reads.

## Evidence

This contract is based solely on the supplied static representation, independently of the prior draft’s claims.

The represented widths, conversions, shifts, masks, direct accesses, retained values, repeated writes, and final arguments support the established behavior. Missing global declarations and unresolved indirect interfaces limit stronger conclusions.

Record-like offsets and text-like constants suggest possible intent only; neither interpretation is an acceptance requirement.

No tools, external implementation inspection, runtime execution, or tests were used.
