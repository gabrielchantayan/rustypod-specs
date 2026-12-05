<!-- Trusted provenance: F-2abb6b6c3b13; snapshot 97be799c828e38f6392d8a35b84a1617ea63f9ce2d9553d7fd9e0b775b9b08db; static analysis only. -->
# F-2abb6b6c3b13

## Purpose

F-2abb6b6c3b13 performs an ordered sequence of indirect calls, computed memory accesses, and shared-state updates, followed by an unconditional repeating call-and-write cycle.

Its established observable product is an execution trace, not a returned result. If execution reaches the final cycle and its dependencies continue returning normally, no normal return occurs.

Initialization, reset, and supervisory purposes are **inferred intent only**. The supplied representation does not establish a device, protocol, operating environment, or meaning for the addressed storage.

This contract distinguishes:

- **Established static evidence:** operations and data dependencies displayed in the supplied representation.
- **Inferred intent:** plausible interpretations, not behavioral guarantees.
- **documented_only:** unresolved behavior requiring additional evidence.

No runtime tests have been performed.

## Interface

### Explicit inputs

| Input | Represented width | Established use |
|---|---:|---|
| First argument | 32 bits | No explicit use in the displayed body. |
| Second argument | 32 bits | No explicit use in the displayed body. |
| Third argument | 32-bit address-like value | Used as a halfword destination and as a numeric operand in address calculations. |
| Fourth argument | 16 bits | Repeatedly stored during the opening halfword sequence. |

Let **P** denote the third argument’s numeric address and **V** the fourth argument.

The third argument does not establish an array interface. Multiplying its numeric address by 2, 64, or 128 is not ordinary indexing relative to that address. No length, capacity, ownership indicator, or explicit error output is represented.

### Additional execution inputs

Execution also depends on:

- Incoming control-link state, which determines the first indirect-call target.
- An incoming 32-bit register quantity used after a left shift by four.
- An incoming 16-bit register quantity used after a left shift by five.
- Shared storage and computed memory contents.
- Call results represented as 32-bit values or paired 32-bit components of 64-bit results.
- Additional register outputs from calls, including address-like outputs.

The four explicit arguments therefore do not determine the trace.

### Outputs, widths, and preconditions

No return value or normal completion signal is represented.

Explicit accesses distinguish 8-bit bytes, 16-bit halfwords, and 32-bit words. Some calls have represented 64-bit results whose low and high 32-bit portions are used separately. Whether these are genuine wide returns or reconstructed paired-register outputs is **documented_only**.

Address formulas below use a **conditional 32-bit bit-vector interpretation**: arithmetic retains the low 32 bits, and narrowing stores retain the low 8 or 16 bits. This describes apparent widths without asserting portable signed-overflow or signed-left-shift semantics.

Continuation requires every encountered call target and memory access to be valid for the actual execution environment. The routine does not enforce those conditions. Endianness, alignment requirements, permissions, and physical address interpretation are **documented_only**.

## Behavior

### Entry calls and opening halfword stores

Four indirect calls precede the first explicit store:

1. A call receiving twice P and the incoming auxiliary word shifted left by four.
2. A call with no displayed arguments.
3. A call receiving twice P in both displayed argument positions.
4. Another call with no displayed arguments.

The first target depends on incoming control-link state. The other opening targets derive from embedded constants. No displayed arguments does not establish an absence of meaningful machine-register inputs or side effects.

Let **H** be the low 16 bits of the incoming auxiliary halfword shifted left by five, and **Q** the low 16 bits of P shifted left by seven. The opening stores are:

| Store positions | Halfword destinations and values, in order |
|---|---|
| 1–2 | V at 2P; H at P |
| 3–4 | V at 128P; H at 64P |
| 5–10 | Three repetitions of V at 128P, then Q at 64P |
| 11–18 | Four repetitions of zero at 128P, then Q at 64P |

These are eighteen distinct store events. Aliasing does not permit replacing them with a final-value-only operation. No halfword read from P is explicitly represented before its overwrite.

### Separate shared-base reads and six clearing stores

For this section, **shared base** denotes the represented 32-bit base-like shared location, not a cached value.

The body performs three separate reads before the first clearing store:

- First, it saves a shared-base value for four later large-scale destinations.
- Second, it rereads the shared base and saves the destination obtained by multiplying that read by 32.
- Third, it reads the shared base again to determine the destination multiplied by 64.

The six zero halfword stores then occur in this order:

| Order | Destination |
|---:|---|
| 1 | 64 times the third read |
| 2 | Saved destination from 32 times the second read |
| 3 | 1,048,576 times the first saved value |
| 4 | 524,288 times the first saved value |
| 5 | 1,048,576 times the first saved value |
| 6 | 524,288 times the first saved value |

No call intervenes between these reads, but their equivalence is not established. Shared-memory behavior, external modification, and access-sensitive storage remain unresolved. The first two stores also do not cause the saved destinations or saved first value to be recomputed.

### Five explicit reset-related clears

Use **R** for reset-related shared storage. The clears and later direct reads use differently represented symbol views; exact widths and overlap are unresolved. These labels do not assert hardware semantics.

There are five explicit clears of the reset-related storage:

| Clear | Placement |
|---:|---|
| 1 | Immediately after the six shared-base-derived halfword stores. |
| 2 | After the following four-call group, which includes calls with four zero arguments and two zero arguments. |
| 3 | After the next call group, which propagates results through subsequent arguments, including a left-shift-by-eight form. |
| 4 | After the extensive call-derived halfword stages and their final four large-scale zero halfword stores. |
| 5 | After the later twelve zero-derived halfword stores, before another result-producing call group. |

Calls separate these events. An earlier clear does not make a later clear redundant or establish any intervening value of R.

Following the third clear, calls propagate low and high result components into further calls. High components shifted left by 16 become address-like quantities used in the middle halfword stages. No represented success check precedes use of those results.

### Call-derived halfword stages

For an address-like quantity **B** formed from a result component shifted left by 16, recurring halfword destinations include:

- 2B.
- B plus the logical right shift by 14 of B masked to its low 24 bits.
- B.
- 256B.
- 256B plus a later call result.

The trace includes ordered writes at 2B, then the masked-offset destination, then 2B or B. Later stages write at the result-adjusted 256B destination before writing at 256B itself. Calls separate stages and can affect subsequently accessed storage.

Values include zero, a halfword retained from an earlier stage, and narrowed shifted address-like quantities. Under the conditional arithmetic interpretation:

- B has sixteen zero low bits.
- Narrowing B, twice-left-shifted B, B shifted left by eight, or B shifted left by ten to a halfword yields zero.
- Masking B to 30 bits, shifting right by 20, then left by 15 and narrowing to a halfword can retain only bit 20 of B, placed at stored bit 15.

These reductions do not eliminate observable writes.

A later stage derives a smaller address from the low 24 bits of an address-like quantity shifted right by eight. It writes at twice that smaller address, then at the smaller address, before further repeated writes through the preceding address-like quantity. Four large-scale zero halfword stores follow, then the fourth reset-related clear.

### Explicit zero-derived accesses

After further calls, explicitly zeroed retained quantities determine twelve halfword destinations. No displayed assignment changes those quantities before the stores.

All twelve stores therefore target numeric address zero and carry zero under the displayed dataflow. They comprise repeated pointer/doubled-pointer stores and additional scaled-address pairs. There is no null check or bypass.

The fifth reset-related clear follows.

Subsequent calls supply another halfword destination and additional address-like register outputs. The body writes zero through those outputs, sometimes repeatedly at both the output address and twice that address.

Whether address zero is mapped, access-sensitive, or invalid is **documented_only**. A safe no-op is not represented behavior.

### Byte-selected transfers and word slots

Much of the later body alternates call groups with byte transfers.

For a genuine byte-selected transfer:

- An unsigned 8-bit selector is read through a computed address.
- The selector is zero-extended.
- One byte is written at numeric address selector + 17.

Only this layout establishes the inclusive destination range 17–272. Selector sources include scaled quantities plus one, with scale factors such as 2, 4, 16, 64, 128, 1,024, 2,048, and larger factors.

Transferred values include zero, low bytes of separately read words, and bytes extracted from shifted call results. Where a selector and a separate source word occur in one expression, both reads precede the write; their relative evaluation order is not established unless separately sequenced.

Selectors are frequently reread after calls. Reusing an earlier selector is not generally equivalent.

Word stores use destinations such as four times a quantity plus 20, sixteen times a quantity plus 20, and other scaled quantities plus 20. These formulas do not establish an object model, bounds, allocation, or ownership.

### Other shared storage: initial write, saved reads, and fresh reads

Use **S** for the other shared location involved in these operations. Its values participate in 32-bit calculations; the precise shared-symbol access width and overlap remain unresolved.

The meaningful events occur in this order:

1. **Initial zero write.** After the last group of halfword writes through additional call-register outputs, S is explicitly assigned zero. Calls and a long series of computed writes follow.

2. **First saved read.** Much later, immediately after a word store derived from a wide result’s high component, S is read and captured. Calls intervene before this captured value, shifted left by five, is stored into a call-derived word slot. That store uses the saved read, not a fresh read of S.

3. **Second explicit clear.** After later record-like transfers and intervening calls, S is explicitly cleared again.

4. **Post-call reread.** Five calls follow that clear. Their final result determines a word-slot destination, which receives zero. Only after that computed store does the body reread S and retain its value. Neither the calls nor the computed zero store are established to preserve S.

5. **Use of that saved reread.** Subsequent direct reset-related destination writes use the low byte of the retained S value and, later, its logical-right-shift-by-22 form. Intervening calls do not turn those uses into fresh S reads.

6. **Fresh destination-producing read.** Later, after another word read and word store described below, S is read anew. This fresh value multiplied by 33,554,432 determines a destination retained across another five-call group. The later word store uses that saved destination plus 20.

Thus S’s initial zero, first captured value, post-clear captured value, and fresh destination-producing value are distinct events and may differ.

### Direct reset-related reads are not selector loads

Three later sites read the reset-related shared view directly:

- **Earlier direct read:** after a call group, the value is captured and a zero byte is written at that value plus 17. Calls then use the captured quantity. A subsequent operation reads an unsigned selector byte at twice that saved quantity plus one; that subsequent load is a separate memory access, not another direct R read.

- **Direct read after S’s post-clear reread:** after further calls, the body reads the reset-related view directly to determine a byte destination at that value plus 17. The stored byte comes from the retained S value.

- **Fresh direct read after another call group:** the reset-related view is read again and captured. A byte at that captured value plus 17 receives the low byte of retained S shifted right by 22. Five more calls intervene before the captured reset-related value, multiplied by 64, determines a 32-bit word-read address.

Let **M** denote that last word-read result. M is stored at 4M + 20. The fresh S read described above then determines a second, saved destination; after intervening calls, M is also stored there plus 20.

The direct reset-related reads are not established to be unsigned-byte selector loads. The 17–272 destination bound must not be applied to them without resolving their actual widths and conversions. The later word read uses the saved reset-related value, not a reread after the intervening calls.

### Record-like accesses and repeated low-address reads

Later accesses include 32-bit reads at a computed base and base + 4, and passing base + 12 to calls. These offsets establish access layout only, not a record type.

The body also writes bytes at computed offsets 1, 17, and 28. At one retained base it writes byte 8 at offset 17, makes calls, and then writes byte 5 at that same offset.

The fixed word at numeric address 0x44 is read separately at three sites:

1. For an argument to a call after the byte-8 write.
2. Again for an argument to a later call after the byte-5 write and intervening calls.
3. Much later, for a word store at a call-derived quantity multiplied by eight, plus 20.

These are fresh reads, not reuse of one obtained word. Other calls and writes intervene.

A subsequent word transfer reads from an extracted quantity plus 0x44. That is a distinct computed address; it coincides with fixed address 0x44 only when the extracted quantity is zero under the applicable arithmetic.

### Shared result and terminal cycle

A later unsigned 32-bit call result is logically shifted right by 18 and written to shared result storage. The represented stored value is therefore in 0–16,383. Calls receive the shifted value afterward; this is not a completion indication.

Further calls and word-slot stores precede the final cycle.

Immediately before that cycle, a retained address-driving quantity is zero. The body reads an unsigned selector byte at numeric address one and writes the low byte of a newly call-derived word shifted left by two at selector + 17.

Each cycle then:

- Performs a five-call group.
- Rereads the unsigned selector byte at address one.
- Writes at selector + 17.
- Performs another five-call group.
- Retains the final result shifted left by two for the next cycle’s arguments.

The first cycle’s byte value is the low byte of the retained pre-cycle shifted word logically shifted right by 22. A separate quantity supplying that byte value is then set to zero, so the second and subsequent cycles write zero.

The selector remains freshly read every cycle. No exit condition is represented.

## Side effects

The explicit footprint includes byte, halfword, and word stores, shared-symbol reads and writes, computed memory reads, and indirect calls. It is not confined to a caller-provided buffer.

Repeated accesses remain distinct even when addresses or values coincide. Device semantics, volatility, and external modification are **documented_only**.

No allocation, release, ownership transfer, borrowing duration, or lifetime extension is established. Passing an address to a dependency does not establish whether that dependency retains, owns, modifies, or releases it.

No explicit validation covers call targets, null addresses, alignment, permissions, overflow, returned addresses, selectors, or record bounds. No error result, recovery, rollback, or cleanup path is represented. A fault or nonreturning dependency can stop the trace after earlier effects have occurred.

Thread safety, reentrancy, synchronization, and access atomicity are **documented_only**.

## Dependencies

F-2abb6b6c3b13 is the only supplied opaque function identity. No identities are supplied for its indirect-call dependencies; those identities are **documented_only** rather than invented.

Established dependency characteristics include varying displayed argument counts, word and paired-word results, additional register outputs, and target derivation from incoming state or embedded constants.

No dependency is established to preserve shared storage, pointed-to memory, selectors, or ownership state. Repeated target-construction patterns do not establish identical callees or purposes.

## Acceptance examples

These are conditional static deductions, not executed tests.

1. **Opening order:** if entry calls return and destinations are writable, V is stored at 2P before H is stored at P. Reversing them does not preserve the trace.

2. **Three shared-base reads:** if the three reads yield 1, 2, and 3, respectively, the clearing destinations are 192, 64, 1,048,576, 524,288, 1,048,576, and 524,288. A single cached base is not equivalent.

3. **Aliased opening stores:** if P is zero and zero-address halfword accesses are valid, all eighteen opening stores target zero but remain eighteen events.

4. **Saved S value:** if the first saved S read yields 3 and intervening calls change S to 9, its later shifted-value store carries 96 under the conditional arithmetic interpretation, not 288.

5. **Clear versus reread:** if calls or the computed zero store after S’s second clear change S, the subsequent explicit S read captures the resulting value, not a guaranteed zero.

6. **Selector versus direct shared read:** an unsigned selector of 255 produces destination 272. A direct reset-related read is not automatically constrained to that range.

7. **Saved reset-related base:** if the last direct reset-related read captures 2, later modification of that shared view does not change the represented word-read address of 128 derived from the saved value.

8. **Repeated fixed-word reads:** if the word at 0x44 changes between its first and second call-argument read sites, those calls can receive different words. Caching the first read is not equivalent.

9. **Terminal behavior:** if the final cycle is reached and dependencies keep returning, normal return is not accepted. From the second cycle onward its explicit byte value is zero, but the destination still depends on a fresh selector.

## Uncertainties

The following remain **documented_only**:

- Accuracy of the reconstructed boundary, signature, call targets, and control flow.
- Whether the unconditional cycle matches executable behavior.
- Shared-symbol widths, conversions, overlap, and aliasing.
- Platform arithmetic for signed shifts and overflowing expressions.
- Endianness, alignment, valid address ranges, and memory permissions.
- Relative order of reads not separately sequenced.
- Dependency signatures, effects, failures, and ownership behavior.
- Whether represented wide results are true 64-bit returns.
- Intended initialization, reset, or supervisory meaning.
- Effects of regions reported as removed from the representation.

These unknowns prevent a complete executable replacement contract. They do not justify adding validation, suppressing low-address accesses, caching fresh reads, or assuming successful completion.

## Evidence

This contract is based solely on the supplied static representation. Observable distinctions include the three shared-base reads, six ordered clearing stores, five reset-related clears, distinct saved and fresh S reads, three later direct reset-related reads, repeated fixed-address word reads, and the unconditional terminal cycle.

The representation also reports removed regions and overlapping shared symbols, limiting confidence in completeness and typing. Comments and attached names establish no subsystem semantics.

No dependency bodies, machine instructions, platform documentation, or runtime traces were supplied. No runtime tests have been performed.
