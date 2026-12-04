<!-- Trusted provenance: F-dbdd5de928d7; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-dbdd5de928d7

## Purpose

F-dbdd5de928d7 performs an ordered sequence of indirect dependency calls, computed memory accesses, and shared-state updates, then enters an unconditional loop. No normal return is represented.

The contract concerns observable calls, access widths, retained observations, and ordering—not merely final memory contents. Repeated writes and fresh reads remain significant even when their addresses or values coincide.

**Inferred intent:** The clearing patterns may indicate initialization or control sequencing. No specific subsystem purpose is established.

**Scope:** This specification describes the supplied static representation. Implicit machine-state inputs, unresolved dependencies, overlapping shared storage, and low-address accesses prevent a complete executable ABI or memory-map contract.

## Interface

### Explicit inputs

| Argument position | Represented form | Established use |
|---|---|---|
| First | 32-bit opaque value | No explicit consumption shown |
| Second | 32-bit opaque value | No explicit consumption shown |
| Third | Pointer in an apparent 32-bit address domain, nominally addressing a signed 16-bit element | Supplies both direct and numerically scaled addresses |
| Fourth | 16-bit opaque value | Supplies initial halfword-store payloads |

The third argument does not establish an ordinary array interface. Multiplying its numeric address is distinct from accessing adjacent elements.

No explicit use of the first two arguments is shown. Their relevance to incompletely represented machine-level call arguments remains unknown.

### Implicit inputs

Execution also consumes:

- Entry machine state used to derive the first indirect target.
- An implicit word shifted left by four for that invocation.
- An implicit signed halfword shifted left by five for early stores.
- Secondary call-result values with unresolved production conventions.
- Shared locations and computed memory contents.

These inputs have no established default values.

For description, this document gives shared storage the following **contract labels**, without asserting independent objects or non-aliasing:

- **Shared base:** read three times during the first clearing phase.
- **Control state:** repeatedly assigned zero before the extended byte-and-word region.
- **State A:** initially assigned zero, later read for payloads and address formation, and explicitly cleared again.
- **State B:** directly read for byte destinations, call operands, and a later word-read address.
- **State C:** assigned an unsigned shifted call result near the end.

Their declarations and overlap relationships are not fully supplied. Word-valued uses do not independently establish every shared location’s physical access width.

### Outputs, ownership, and preconditions

No return value, success indicator, output length, or error code is established. Outputs are dependency invocations, memory writes, shared-state changes, and continued looping.

Reaching any operation requires all preceding calls and accesses to complete. Indirect targets must be callable under the actual ABI; computed destinations must be accessible and satisfy platform alignment requirements. No visible validation enforces these conditions.

No allocation, release, or ownership transfer is identified. Dependencies may have undisclosed lifetime effects. Neither the third argument nor result-derived addresses may be assumed retained, consumed, freed, or preserved by callees.

## Behavior

### Widths and arithmetic

The representation exposes 8-bit byte, 16-bit halfword, and 32-bit word accesses in an apparent 32-bit address domain. Some call results are represented as 64 bits and consumed as separate low and high 32-bit portions. This may represent a multi-register convention rather than a language-level scalar result.

Narrow stores retain the low destination-width bits. Byte order is unknown; access widths must not be replaced with an invented serialization.

Address calculations use multiplication, shifts, masks, and addition. Checked, saturating, or arbitrary-precision arithmetic is not established. Exact executable treatment of overflowing signed arithmetic or negative signed left shifts is **documented_only**.

Established unsigned calculations include:

- A mask of `0x00ffffff` retains 24 bits.
- A mask of `0x3fffffff` retains 30 bits.
- A 32-bit unsigned value shifted right by 18 is at most `0x3fff`.
- Shifting that reduced value right by 19 produces zero.
- A value masked to 30 bits and shifted right by 20 is at most `0x3ff`.

### Initial calls and argument-derived halfword writes

Let **P** be the numeric third-argument address, **V** the fourth argument, and **H** the implicit signed halfword.

Four indirect invocations precede the first explicit store. The first receives `2P` and the implicit word shifted left by four. The third receives `2P` in both displayed operand positions. The second and fourth have no displayed explicit operands.

After those calls return, the halfword-write order is:

1. V at `2P`, then the truncated value of H shifted left by five at P.
2. V at `128P`, then the shifted-H halfword at `64P`.
3. Three pairs consisting of V at `128P`, then the low 16 bits of P shifted left by seven at `64P`.
4. Four pairs consisting of zero at `128P`, then that same truncated shifted-P value at `64P`.

Thus `128P` receives four V writes followed by four zero writes. Aliasing combines effects in execution order; it does not remove accesses.

### Three shared-base observations and six clears

The initial shared-base clearing phase contains **three distinct reads**, in this order:

1. A value retained for all four large-scale destinations.
2. A fresh value used to form the scale-by-32 destination.
3. Another fresh value used to form the scale-by-64 destination.

Only then are six halfword zero stores performed:

| Store order | Destination |
|---|---|
| 1 | 64 times the third observation |
| 2 | 32 times the second observation |
| 3 | 1,048,576 times the first observation |
| 4 | 524,288 times the first observation |
| 5 | Repeat store 3’s destination |
| 6 | Repeat store 4’s destination |

No dependency call appears between these three reads. Nevertheless, replacing them with one observation requires an additional stability assumption about the storage and execution environment.

Control state is then assigned zero. Five explicit control-state clears occur before the extended byte-and-word region, separated by other work. Calls between clears have unknown effects; a clear does not establish persistent zero contents.

### Result-derived halfword phases

Subsequent call groups pass zero operands, earlier results, shifted results, and separately represented result halves. No visible success branch or recovery path accompanies them.

Several halfword bases are formed by shifting result-derived words left by 16. Accesses include:

- Twice such a base.
- The base itself.
- The base plus its masked low 24 bits shifted right by 14.
- A dependency result plus 256 times a retained base.
- The address at 256 times that base.

The phase carries selected halfword payloads into later groups, clears some destinations before related writes, and repeats both zero and payload writes. Some payloads become zero when a 32-bit base with 16 low zero bits is shifted further and narrowed to 16 bits. This is a conditional arithmetic fact, not a guarantee about unresolved dependency effects or executable reconstruction.

Later operations derive smaller bases from masked portions, perform further paired halfword writes, and clear destinations scaled by large powers of two.

A following zero-derived group attempts **twelve halfword zero stores at numeric address zero**. These are accesses, not null checks.

Another dependency result supplies a halfword base cleared first at twice the base and then at the base. Four further secondary-result groups follow: the first three each perform that zero-store pair twice; the fourth performs it once. The secondary results’ origins and ABI validity remain unresolved.

State A then receives an expression that reduces to zero in the representation.

### Byte selectors and word-field accesses

The extended middle region repeatedly reads an **unsigned byte** from a computed address, adds 17 to that byte’s numeric value, and writes one byte at the resulting address.

Such selector-directed destinations range from 17 through 272. The selector read is not a pointer-sized load. Payloads include zero, truncated shifted results, and low bytes of loaded words.

Selectors are frequently reread after dependency calls. A retained earlier selector cannot replace a fresh observation without an independently justified stability assumption.

Word operations commonly access a scaled value plus 20 bytes, but the scales differ. Payloads include zero, widened selectors, scaled results, retained shared-state observations, and computed word loads.

Limited layout relationships are established: some accesses read a word at a computed base, another word four bytes later, and pass the address twelve bytes beyond the base to a dependency. These facts do not establish record type, count, ownership, or unused-field meaning.

Other byte effects include writes at offsets 17 and 1 from a computed base, in that order; a write at offset 28; and a location written with eight and later five across dependency calls.

### Distinct State A observations

State A has three separately significant later observations.

**First retained observation.** After its initial zero assignment and substantial intervening calls and memory operations, State A is read following a computed word store. That observation is retained across further calls, shifted left by five, and written as a word at a new result-derived destination scaled by four plus 20.

The payload comes from that retained observation—not a fresh read at the final store and not necessarily the earlier zero.

**Observation after the second clear.** Much later, State A is explicitly assigned zero again. Five indirect invocations follow. The routine then writes a zero word at four times the resulting address-forming value plus 20. **After that word store**, it rereads State A.

This second retained observation supplies:

- A low-byte payload at a destination obtained from a direct State B read plus 17.
- A dependency operand shifted left by two.
- A later dependency operand shifted right by six.
- A later byte payload shifted right by 22 and narrowed.

Calls, and potentially overlapping direct writes, separate the clear from the reread. Zero is not guaranteed.

**Fresh address-forming observation.** After the later State B-derived word read described below, the loaded word is stored at four times itself plus 20. State A is then freshly read and multiplied by `0x02000000`.

That computed address is retained across another call group. The earlier loaded word is subsequently stored at the retained address plus 20. This address-forming State A observation is distinct from both earlier retained payload observations.

### Distinct State B observations

State B’s direct reads must not be confused with the unsigned-byte selector loads.

**Middle-region observation.** One direct read is converted to an unsigned word and supplies a byte destination at its value plus 17; zero is written there. The observed value survives intervening calls and another selector-directed write. It then supplies the first, second, and fourth operands of a four-operand call, and later supplies an operand shifted left by two.

Only after further calls is a selector byte read at twice that retained value plus one. That selector is a new memory observation, not another direct State B read.

**First later observation.** After the second retained State A observation and further calls, a fresh State B read supplies a byte destination at its value plus 17. The payload is the low byte of the retained State A observation.

**Second later observation.** Dependency calls intervene before State B is read again. This second later observation supplies another byte destination at its value plus 17, receiving the retained State A observation shifted right by 22 and narrowed.

The second later State B observation is retained across five further calls, then multiplied by 64 to form the address of a word read. That loaded word supplies both payload and address-forming uses described above.

There is no established 0–255 bound for these direct State B observations. Their underlying declaration width and extension behavior are **documented_only**.

### Independent observations at numeric address `0x44`

Four word-read events require separate treatment:

1. After a byte location receives eight, a word at `0x44` is read for the second operand of a three-operand call. The other two operands use a retained shifted word.
2. Following intervening dependency calls, that byte location receives five. A fresh word read at `0x44` supplies the second operand of a different, two-operand call.
3. Much later, another word read at `0x44` supplies a word-store payload at eight times a fresh call result plus 20.
4. From that same call result, a value is extracted by masking with `0x3fffffff` and shifting right by 20. After intervening calls, a word at **the extracted value plus `0x44`** supplies another word-store payload, this time at four times a later result plus 20.

The fourth address ranges from `0x44` through `0x443`; accessibility and alignment remain conditional. If the extracted value is zero, it equals `0x44`, but the read remains a distinct later observation.

The fixed address does not make any of these payloads constant. Unknown calls and aliasing writes prohibit reusing an earlier observation without an additional preservation assumption.

### Late state and terminal loop

A late unsigned result is shifted right by 18 and assigned to State C. At that assignment, the value lies between zero and `0x3fff`. Later right-shifting the retained reduced value by 19 supplies zero. State C itself need not remain unchanged across calls.

Before the terminal loop, a byte is read from numeric address one and a truncated shifted result is written at that byte’s value plus 17.

Each loop iteration has two call groups with a direct byte effect between them:

- After the first group, address one is freshly read.
- A byte is written at the new selector plus 17.
- The second group produces a word shifted left by two for the next iteration.
- A separate retained payload becomes zero before repetition.

The first loop-body payload is the low byte of an earlier unsigned word shifted right by 22. Every subsequent loop-body payload is zero. The destination can still change on every iteration.

No loop exit or normal return is represented.

## Side effects

Calls and direct memory accesses form an ordered interaction trace. Duplicate writes, fresh reads, and retained snapshots cannot be replaced solely on the basis of final contents.

A dependency may change shared locations or computed storage. Direct writes may overlap later read locations. No dependency preservation, allocation, release, termination, or error behavior is established.

No locking, atomic synchronization, barriers, or concurrency guarantees are shown. Within expressions containing independent reads, finer machine-level evaluation order is not established.

There is no visible input validation, bounds check, null handling, rollback, or error reporting. An inaccessible address or nonreturning dependency may prevent later effects. Fault delivery and recovery are **documented_only**.

## Dependencies

No dependency identity is independently resolved to an opaque function ID other than F-dbdd5de928d7 itself. The indirect dependencies therefore remain **documented_only**; no invented callee identities are assigned.

Their exposed interface includes calls with no displayed operands, explicit zero operands, addresses, shifted words, previous results, paired result halves, and incompletely represented secondary results.

Repeated target-construction patterns do not prove a common callee. Different constructions do not prove distinct callees. Complete ABIs, clobber sets, ownership effects, and failure contracts are unavailable.

## Acceptance examples

These are conditional static obligations, not executed tests.

1. **Initial order:** With accessible destinations and unambiguous arithmetic, the first direct halfword writes are V at `2P`, then the shifted-H halfword at P. At `128P`, four V stores precede four zero stores.

2. **Distinct shared-base reads:** If the three observations return 2, 4, and 6, respectively, the six zero-store destinations are 384, 128, 2,097,152, 1,048,576, 2,097,152, and 1,048,576. Using one observation for every destination is insufficient unless stability is an explicit additional assumption.

3. **Retained State A payload:** If the first later State A observation is 3 and calls subsequently change the shared location, the identified shifted word-store payload remains 96, subject to the stated arithmetic conditions.

4. **Clear is not preservation:** If State A changes after its second clear but before the reread following the zero word store, the subsequent byte and call payloads derive from the reread value, not the cleared zero.

5. **Fresh State A address:** If the address-forming observation is 1, its later word-store destination is `0x02000014`, regardless of earlier State A snapshots.

6. **Separate State B snapshots:** If the two later observations are `0x20` and `0x30`, the byte destinations are `0x31` and `0x41`. The later word read uses address `0xc00`, derived from the second observation retained across calls.

7. **Independent `0x44` payloads:** If the first two word reads at `0x44` observe different values, their respective call groups receive those different values. The later fixed-address payload read is independent again. An extracted offset of 2 makes the subsequent computed read address `0x46`, conditional on accessible, permitted alignment.

8. **Selector width:** A selector byte of `0x7f` directs its byte store to `0x90`; no pointer-sized selector load is implied.

9. **Literal zero and looping:** Reaching the zero-derived group attempts twelve halfword stores at address zero. Reaching the terminal loop with returning dependencies and successful accesses yields no normal completion; loop-body payloads become zero after the first iteration.

## Uncertainties

The following remain **documented_only**:

- High-level purpose and completeness of the apparent interface.
- Actual calling convention and secondary-result production.
- Exact signed-overflow, signed-shift, and address-conversion semantics.
- Byte order, alignment rules, and low-address validity.
- Physical widths, extension behavior, and overlap relationships of incompletely declared shared locations.
- Ordinary-memory versus device-visible access semantics.
- Dependency identities, preservation, ownership, errors, and termination.
- Effects of omitted regions and fidelity of the represented control flow.

These uncertainties do not authorize invented validation, fallback values, ownership rules, merged observations, or normal-return behavior.

## Evidence

**Established static evidence:** The supplied representation exposes the ordered narrow and word accesses, three initial shared-base reads, distinct State A and State B snapshots, independent fixed and computed low-address word reads, indirect calls, separate result portions, and unconditional terminal loop described above.

**Evidence limitations:** Annotations report omitted unreachable regions and overlapping shared symbols. Implicit entry state and incomplete secondary-result representation limit ABI conclusions. The annotations and prior document do not establish subsystem intent.

**Inferred intent:** Initialization or control sequencing is plausible but non-normative.

**Verification status:** No runtime tests have been performed. Acceptance examples express conditional static behavior, not observed execution.
